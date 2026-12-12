# Alpine Version Support

**Status:** Living document — covers adopting new Alpine Linux versions as
upstream releases them.
**Hub:** [`README.md`](README.md)

---

## When to add a new Alpine version

**Cadence:** Alpine Linux ships a new minor (3.XX) roughly every 6 months, in
May and November.

Upstream publishes the schedule at <https://alpinelinux.org/releases/>. Check
it when deciding whether an adoption pass is due.

Each new Alpine minor reaches an EOL after ~2 years of support. Keep the
most-recent Alpine as the default flex image; keep the previous one or two
Alpines built in parallel for release-branch maintenance.

## Alpine ↔ PHP calibration

PHP's release cadence is yearly (November GA), Alpine's is twice yearly (May +
November). Consequently:

- **A November Alpine *may* ship packages for the November-released PHP.** A
  May Alpine typically inherits the previous November's PHP set with no new
  minor. For November Alpines the timing is tight — the PHP GA and the Alpine
  branch cut are weeks apart — and whether the just-released PHP minor lands
  in the new Alpine's `community` repo depends on upstream packaging. Alpine
  3.25 (branched 2026-11-19, released 2026-12-03) *did not* ship a `php86`
  package even though PHP 8.6 was already GA; `php86` stayed in Alpine
  edge/testing for longer. Verify at
  `https://pkgs.alpinelinux.org/packages?name=php*&branch=v3.<XX>&repo=community`
  before assuming either way, and set `php_versions` to what's actually
  packaged.
- When adopting a November Alpine, the Alpine-vehicle PHP add is complementary
  to the sidecar PHP add (see [php-version-support.md](php-version-support.md)):
  Alpine carries flex/release, the sidecars carry the dev stack's CI matrices.
  If the new Alpine doesn't ship the new PHP minor, the sidecar track advances
  on its own schedule and the Alpine track catches up on a later Alpine (or on
  the same Alpine once `php*` migrates from edge/testing to edge/community and
  rebases down). Keep the two items as separate PRs regardless.

---

## Reference PRs

Read these end-to-end before executing. They're the surface map.

### Alpine add — two PRs: build+test, then promote

Reference PRs: the Alpine 3.24 adoption split into three PRs
([#13656](https://github.com/openemr/openemr/pull/13656),
[#13657](https://github.com/openemr/openemr/pull/13657),
[#13658](https://github.com/openemr/openemr/pull/13658)); the Alpine 3.25
adoption compressed to two by combining the first two
(openemr/openemr#16157 covers build + test in one PR). The older
three-stage numbering is still referenced in prose below for continuity
with the 3.24 reference PRs, but the PR structure is now 2-stage.

1. **PR 1 — build workflow + test workflow** (combined; one PR, two
   workflow files). The reference PRs split these by convention, not
   necessity. The test workflow builds locally
   (`docker compose build --build-arg ALPINE_VERSION=3.<XX>
   --build-arg PHP_VERSION=<Y>` against `docker/flex`) and doesn't pull
   from Docker Hub, so combining them means the test CI validates the
   build workflow's Alpine pick on the *same* reviewable change —
   rather than that validation only firing on the unreviewed nightly
   cron after merge.

   - `.github/workflows/docker-build-3<XX>.yml` — calls
     `docker-build-flex-core.yml` with the Alpine version and master's
     currently-supported PHP range. Runs nightly on a cron schedule,
     publishing images to Docker Hub. `is_default_flex` stays **false**
     here so the new workflow builds images but doesn't claim the
     floating `flex` tag yet. **PHP versions:** master's current range
     only, not Alpine's full `php*` set. The "keep a PHP version after
     master drops it" rule is backward-looking for already-pinned
     `rel-*` branches; a brand-new Alpine line has no `rel-*` pinning
     it yet, so there's no legacy to preserve. Example: Alpine 3.25
     packages `php83`/`php84`/`php85`, master requires `>=8.4.0`, no
     `rel-*` pins `flex-3.25-php-8.3`, so `php_versions` is
     `["8.4", "8.5"]`.

   - `.github/workflows/docker-test-flex-3<XX>.yml` — calls
     `docker-test-core.yml`. Triggers are `push` to master +
     `pull_request`, both path-filtered to `docker/flex` and workflow
     files; no schedule.

   - **`docker/flex/Dockerfile`** — also bump `ARG ALPINE_VERSION=` to
     the new Alpine. This is **not** the "promote to default" semantic
     you might expect: the publishing workflows always pass
     `--build-arg ALPINE_VERSION=…` from their matrix, so the flex
     Dockerfile's ARG default never decides what gets published. What
     the ARG default *does* decide is what the Functionality flex lane
     in `docker-test-container-functionality.yml` builds against,
     because `test_suite.sh` builds with plain `docker build CONTEXT`
     and no `--build-arg`. Bumping flex's ARG in PR 1 therefore wires
     the Functionality flex lane up to exercise the new Alpine
     immediately, without affecting any shipped image. **If you don't
     do this, the Functionality flex lane silently keeps testing the
     old Alpine until the ARG is bumped in a follow-up PR** (the 3.24
     adoption did this as separate #13720 two months later; the 3.25
     adoption surfaced an Alpine regression that this earlier coverage
     would have caught on PR 1 instead of PR 2 — see the gotcha below).
     `docker/release/Dockerfile` and `docker/binary/Dockerfile` stay
     unchanged in PR 1: for those, the ARG default *is* authoritative
     for what ships, so bumping them is PR 2's cutover semantic.

   **Between PRs:** after PR 1 merges, manually dispatch the new
   `docker-build-3<XX>.yml` via `workflow_dispatch` to publish the
   Alpine's images to Docker Hub immediately. A successful dispatch
   proves the publish path works end-to-end and gates PR 2 on
   evidence, not on the calendar. The build is fast — ~2 min, not
   multi-arch — so expect the new `openemr/openemr:flex-3.<XX>-*` tags
   on Docker Hub within minutes. Verify with:

   ```bash
   curl -s "https://registry.hub.docker.com/v2/repositories/openemr/openemr/tags?name=flex-3.<XX>" \
     | jq -r '.results[] | "\(.name)\t\(.last_updated)"'
   ```

2. **PR 2 — promote to default** (reference:
   [#13658](https://github.com/openemr/openemr/pull/13658)). Flips the
   new Alpine's `docker-build-3<XX>.yml`'s `is_default_flex` **true**
   and the previous default's `is_default_flex` **false**, and moves
   the "THIS ALPINE … IS TAGGED AS …flex" header comment block
   between the two workflow files. Bumps `ARG ALPINE_VERSION` in
   `docker/release/Dockerfile` and `docker/binary/Dockerfile` (plus
   `docker/binary/README.md`'s default reference) to the new version
   (release branches keep the Alpine they were cut with; this is a
   master-only flip). Rotates the
   `openemr/openemr:flex-3.<XX>-php-<Y>@sha256:*` pins across the
   compose files that pin version-specific flex tags (3.25 adoption
   was 17 files — `grep -rln 'flex-3.<old>-php-' --include='*.yml'`
   enumerates). Updates `CONTRIBUTING.md` PHP-swap examples and adds
   the new line to `docker/README.md`'s flex tag enumeration.

   **Only version-specific pins need manual rotation.** The easy-dev
   environments (`docker/development-easy*`) pin the bare `flex` tag by
   digest (`openemr/openemr:flex@sha256:*`), and dependabot's
   `openemr-images` group + cooldown exemption rotates those on the
   next scheduled scan after the new Alpine takes over `flex`. The
   insane-dev environment (`docker/development-insane`) and
   `ci/apache_*` pin specific tags (`flex-3.<old>-php-<Y>`), so
   dependabot can't follow the Alpine jump — those are what PR 2
   rotates by hand.

   **Fetching the new digests for PR 2:**

   ```bash
   for tag in flex-3.<XX>-php-<Y1> flex-3.<XX>-php-<Y2>; do
     digest=$(curl -s "https://registry.hub.docker.com/v2/repositories/openemr/openemr/tags/${tag}" \
              | jq -r '.digest // (.images[0].digest)')
     echo "${tag}  ${digest}"
   done
   ```

   **CI the PR 2 exercises automatically** — because it edits
   `docker/release/Dockerfile` and `docker/binary/Dockerfile`, these
   path-filtered workflows run on the PR and validate Alpine 3.<XX>
   against the production Dockerfiles:

   - `Docker release test` (`docker-test-release.yml`) — builds
     docker/release at the new Alpine, runs the production-mode flex
     test suite against the locally-built image
   - `Container Functionality (release, binary, flex)`
     (`docker-test-container-functionality.yml`) — runs
     `container_benchmarking/test_suite.sh` against all three
     variants at the new Alpine
   - `Docker test bats` (`docker-test-bats.yml`) — BATS smoke tests
     for release, binary, and flex at the new Alpine
   - `binary-image` — exercises `docker/binary/Dockerfile` at the new
     Alpine against the openemr-static-binary-forge release pin

   These are the real stage-3 safety net, and they're what justifies
   making the between-PRs cadence flexible: PR 2's own CI run is a
   fuller test than any amount of nightly waiting on PR 1's publishes
   would be.

The `updatecli-docker-pins.yml` scheduled bot proposes the
`docker/release` + `docker/binary` `ARG ALPINE_VERSION` bump on its own
cadence in an `updatecli/alpine-base` PR. **Treat that PR as a tripwire,
not an output.** Its arrival means a new Alpine minor is out and the
adoption pass is due; close it (or let it sit) and fold the two-line ARG
bump into PR 2 so one PR owns the whole cutover. The coupling matters
most when a PHP minor moves in the same window — `docker/release` also
carries `ARG PHP_VERSION` and `ARG PHP_MIN_VERSION`, and those need to
flip in lockstep with the flex matrix and the default PHP, not drift
across a bot PR and a human PR.

**Cadence between the two PRs is flexible.** Earlier guidance said to
wait "a week or two of green nightly runs" before PR 2. The
between-PRs manual dispatch replaces that wait: one dispatch answers
the "does the publish path work" question that the 2-week calendar
window was buying, without the wait. Open PR 2 as soon as the new
tags are up on Docker Hub, unless there's a reason to let additional
`docker/flex/**` PRs accumulate test runs against the new Alpine
first.

## Gotcha: `test_suite.sh` builds with no `--build-arg`

`docker/container_benchmarking/test_suite.sh` builds the image under test
with plain `docker build -t IMAGE_TAG CONTEXT` — no `--build-arg
ALPINE_VERSION=…`. So the three Functionality lanes
(`Functionality release`/`binary`/`flex` in
`docker-test-container-functionality.yml`) build against **whatever
`ARG ALPINE_VERSION=` is baked into each respective Dockerfile as its
default**, not whatever the matrix uses.

This means the Functionality lanes only exercise the new Alpine
*after* its ARG default has been bumped in the Dockerfile. In the 3.24
adoption, `docker/flex/Dockerfile`'s ARG default lagged two months
behind the promote PR (bumped by #13720), during which the Functionality
flex lane silently built every PR against Alpine 3.23 instead of 3.24.

The 3.25 adoption surfaced a concrete consequence: Alpine 3.25's
`php85-pecl-xdebug 3.5.3-r0` SIGILLs when the `xdebug.log` ini
directive is set (`zend_extension=…/xdebug.so` + `xdebug.log=…` →
instant `Illegal instruction (core dumped)`, reproducible outside
OpenEMR entirely). This blows up the Functionality xdebug sub-test
(binary skips xdebug; flex-at-3.24 isn't affected; **release at 3.25
crashes**). Bumping flex's ARG default to the new Alpine in PR 1 would
have caught this on the first PR of the adoption pass. See the PR 1
step above.

## Keeping older Alpines alive

The "Not touched" principle from PHP drops applies symmetrically here: don't
delete `docker-build-3<old>.yml` / `docker-test-flex-3<old>.yml` just because
a newer Alpine is now default. The release branches (`rel-<NNN>`) build against
whichever Alpine was current at their release, and those workflows are the
authoritative source for their flex images. Alpine retirement is a separate,
later decision tied to Alpine's own EOL schedule, not tied to adopting the
next version.

### Caveat: Alpine `community` package shelf-life

Alpine distinguishes two package repositories: `main` is supported for the
full ~2-year branch lifetime; `community` is supported only until the *next*
stable release (~6 months). **PHP lives in `community`.** The moment Alpine
3.<N+1> ships, Alpine 3.<N>'s `community/php*` packages stop getting upstream
security fixes — well before the 3.<N> branch itself EOLs.

Impact: retaining an older Alpine line for release-branch maintenance (e.g.
`rel-830` on Alpine 3.23 after 3.24 ships) means that release branch's PHP
packages are already past upstream security support. Factor that into
release-branch maintenance decisions — the `rel-<NNN>` branch should move
off an Alpine line sooner than the branch EOL suggests, or accept running on
unpatched PHP for the gap.
