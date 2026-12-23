# Changelog

All notable changes to shipsecure-mcp are recorded here. Versions follow [semantic versioning](https://semver.org): patch for fixes, minor when the product changes shape, major when something breaks.

## [0.2.3] - 2026-12-23

### Security

- **hono 4.13.26 or later.** The MCP SDK pulled in hono 4.13.23, which has a medium input-validation advisory (CVE-2026-154431, GHSA-fchq-xxfc-3c5m); the override now asks for 4.13.26 or later. shipsecure-mcp serves over stdio and does not load hono's server code. No tool changes.

## [0.2.2] - 2026-12-21

### Fixed

- **A low or medium development-only advisory with no published fix no longer stops `ship_run`.** Preflight now lists such findings as information ("N dev-only finding(s) with no published fix (not in the package)"), as `patch_status` already did. Before, it raised a WARN that `ship_run` could never accept, because it never waves through a vulnerability warning, so every ship stopped at step 1 until the upstream package published a fix, and the steps had to be run one at a time. Runtime findings, findings that have a fix, and high or critical development-only findings (they can still reach the build machine) still raise the WARN and still stop the run; a reviewed audit exception is the way past one of those. Nothing in the published package changes.
- **Preflight follows the route a ship publishes by.** `ship_run` with `via` set to a route other than the project's configured one ran the configured route's checks: a staged ship of a trusted project demanded a trusted-publishing `release.yml` and warned about a refusing Actions, and a trusted ship of a staged project skipped those checks. The route's checks now follow the route the ship uses.
- **TypeScript 7.1.2.** The compiler moves from 7.0.2 to 7.1.2 (a development dependency: the published package is built with it, nothing in it changes). Typecheck, build and all tests pass with it.
- **An audit exception with `paths` no longer covers a finding whose install location is unknown.** `.github/audit-exceptions.json` entries with `paths` are meant to cover only those installed copies, but a finding with no known location (a Snyk finding npm audit did not also report, or one in another ecosystem) skipped the check and was accepted on advisory and package alone. Such a finding is now not covered, so it stays visible and blocks as it should. For a Snyk finding that npm audit also reports, the install locations npm audit gives are the ones checked. An entry without `paths` still covers every copy.
- **A tap at the last second is no longer cut off.** An approval link close to its five minutes is replaced with a new one, which ends the process behind the old link. If the maintainer had tapped just then, npm was already publishing and the replacement could cut that off. Before a link is replaced, and before a link that is still unused after the wait is handed back as "tap this", `ship_npm_publish` now asks npm where the stage stands: when it shows approved, nothing is replaced, no new tap is asked for, and the call says the publish is finishing and to call again to verify it.
- **The npm cache warm-up is safer and quieter.** It runs in a folder of its own, not the shared temp folder, and against the configured registry. A failed warm-up is forgotten after a minute instead of for the life of the server, is reported once instead of twice, and a dry run waits at most 15 seconds for it.
- **The warm-up matches the real calls.** The configured registry is now an argument for npm itself, after the package, as in every real call, so where npx fetches npm from stays what the maintainer's own npm config says. A dry run that stops waiting for the warm-up says so instead of reporting it as done. A "stage is approved" answer vouches for a tap in flight only when the stage's own id is known, and the note that avoids repeating a warm-up message compares whole lines.
- **Retries are tighter.** Only `E502`, `E503`, `E504`, an HTTP 502/503/504 or the words "502 Bad Gateway" and the like, and an `ENOENT` code count as passing; a bare number or word elsewhere in an error no longer does. A read that failed after more than 30 seconds (a hung connection) is not tried again, so one call never costs several times its own timeout. The answer of a registry read that is tried again is released.
- **A Snyk finding with no dependency path now counts as runtime.** An empty path list was read as development only, so such a finding could never block a ship. With no evidence either way it now counts as runtime, so a high or critical one blocks.

- **snyk 1.1309.1 and @types/node.** snyk, which the vulnerability scan runs, moves from 1.1309.0 to 1.1309.1; it takes newer cross-spawn, tar and @sentry/node fixes inside its own bundle. @types/node is a development-only type package. A live `vuln_scan` ran with the new snyk before it shipped.

- **MCP SDK 1.32.3 and snyk 1.1310.0.** The SDK moves from 1.32.2 to 1.32.3 (shipsecure-mcp serves over stdio; the changed files are mostly its HTTP, OAuth and example code, which this server does not load). snyk, which the vulnerability scan runs, moves from 1.1309.1 to 1.1310.0, with newer tar-fs and Go runtime fixes inside its own bundle. A live tool call through the built server and a live `vuln_scan` ran with both before they shipped.

## [0.2.1] - 2026-12-06

### Security

- **cross-spawn 7.1.2 and hono 4.13.23.** cross-spawn 7.0.6 has two critical command injection advisories and a high argument injection advisory (CVE-2026-137197, CVE-2026-137198, CVE-2026-137199); the direct dependency now asks for 7.1.1 or later. The MCP SDK pulled in hono 4.13.16, which has four medium advisories (CVE-2026-137483 to CVE-2026-137486); an override keeps it at 4.13.18 or later. No tool changes.
- **A development-only vite advisory is closed. Nothing in the published package changes.** vite moves from 8.3.8 to 8.4.1 under vitest (CVE-2026-140098, GHSA-qppr-rxr4-jjq2), and rolldown and postcss move with it. Only the test runner uses vite. picomatch 4.0.7 (CVE-2026-138148), also used only by the test runner, has no fixed release yet.

### Changed

- **The npm approval link arrives sooner and is never hidden.** Before staging, shipsecure-mcp fills npx's cache for the npm version it uses, so the first npm call is not the slow one. A read that fails once in a way that passes (a cache file that was not there yet, a dropped connection, a 502, 503 or 504 from the registry) is now tried again, up to twice, instead of stopping the ship; a publish or an approval is never tried again, and a failure that stays (an unknown command, a refused sign-in, a missing package) is shown as it is. While an approval link waits for its tap, a call returns after one short round with the live link first and how old it is, and a link close to the five minutes npm gives it is replaced with a new one that says it replaces the old one. `ship_run` waits at most 120 seconds per call by default.
- **The verification report names the route the ship used.** Its publishing route follows the route asked for, not only the project's setting.

- Development tooling: vitest 5.1.2 and newer Node type definitions.

- Development tooling: newer Node type definitions.

## [0.2.0] - 2026-11-27

### Added

- **`ship_run` ships a release in one call.** It walks the ship-day checklist: preflight, release commit, push, private tag and Release, npm, the public docs, the public tag and the six-artifact check. It runs each step's dry run itself and goes on only when that dry run holds no FAIL and no WARN. Anything unexpected stops it with the checklist, the lines that stopped it and an alert. With staged publishing, the npm sign-in link comes first and the approval link comes back as the first line of the result; the public docs sync runs while npm reviews. Every call first reads what is true (the commit, the push, the tags and Releases, what npm serves, the public checkout) and continues at the first step not done, so calling it again after a tap or a stop repeats nothing, and after a finished ship it says so. It never publishes with a token. Whatever a read says about npm, the publish step always runs its verification before any docs move, a tag counts as done only with its Release carrying the SBOM and verification report, only one ship runs per project at a time, and a ship stops when commits were added after the release commit or when a tag push would publish by itself on a staged ship. A WARN is accepted only by naming its step and its exact line after a stop has shown it, and never one about verification, scans, publishing or CI. `ship_tag_release` now refuses a tag push that would publish through trusted publishing whenever the ship's route is not trusted, whatever the project's configured route is.

### Changed

- **`finish_feature` and `land_fix` say when a merge buried the branch's changelog entry.** Merging develop into a feature branch can leave its new bullet under an older released version heading, so the branch looks as if it added no `[Unreleased]` entries. The refusal now names the stray entry and says to move it into `[Unreleased]`. The skill's lessons and ship-day prep list also record what the 0.17.11 / 1.10.11 ship showed: measure the built server's tool count, repair a corrupted npm cache when no sign-in link prints, keep approval-link waits short, close a stalled Dependabot PR yourself when Actions is refused, and use the CLI for a rebuilt server until the client restarts.

- **A ship pushes once.** Local commits that are not pushed yet, such as an earlier Dependabot update, no longer warn in preflight and no longer stop the next `dependabot_apply`. The release commit goes on top and one `ship_push` gates and pushes them together, so the gate runs once, in a clean checkout.

- **Dependency update:** snyk 1.1309.0, the scanner the dependency check runs.

## [0.1.2] - 2026-11-22

### Changed

- **The public sync moves the public tool counts itself.** The first "N tools" claim in each `public:` `toolCountFiles` entry follows the private count at the tag, in the same docs commit. Before, a count change meant a hand edit and an extra commit in the public repository, which then failed preflight's "public repo level with its remote". Preflight now reports differing public counts as information, not a warning.
- **`ship_npm_publish` takes `waitSeconds` (10 to 300)** as a shorter alternative to `waitMinutes`, so an approval wait polls in short rounds and a fresh link reaches the maintainer sooner.
- **The ship-day guide adds a prep list, batching and a links rule.** Take every Dependabot PR before the word to ship (a conflicting one gets a rebase comment and is not waited for), draft the RELEASING.md paragraph early, batch each step across projects, and paste every sign-in or approval link into the chat itself the moment it exists.
- **A ship tests the same content once.** A gate that passed in a clean checkout is remembered by the commit's content, the gate and install commands, the repository and the Node version and machine it ran on, so `ship_push` and `local_gate` do not run it again on a commit with the same tree within the hour, and still record the result. `reuseGate: false` in a project always runs it. When a project verifies on your computer, `ship_release_commit` commits first and gates that commit in a clean checkout, undoing the commit if the gate fails. A failed gate is never remembered.
- **A ship scans each commit once.** `ship_tag_release` reuses a clean scan of the same commit from `ship_push` within the last ten minutes and says so; a scan with a gap or a blocking finding is never reused. The verification report still carries the scan summary.
- **Staged publishing checks who staged a version.** A checksum, listed by npm or remembered here, counts only when the account signed in now is the one that staged it, and a stage npm names no account for is refused.
- **The public docs commit message is scanned for private data** like every other line bound for the public repository.
- **On Linux, the npm approval runs under `/bin/sh`**, whatever your own shell is.
- **The example config leaves `autoShip` off**, so a scheduled run ships on its own only once you turn it on.
- **The ship-day guide starts the npm sign-in first** and runs the steps that do not wait for npm side by side while npm reviews a staged package.

- **Development dependency update:** vitest 5.1.1.

## [0.1.1] - 2026-11-10

### Fixed

- **Approving a staged release from the chat hands you the link.** npm gives its approval link only when it runs in a terminal, so shipsecure-mcp now runs `npm stage approve` in one on macOS and Linux. Before, the link came back masked and you had to approve from a terminal yourself.
- **A release you approved is verified even after npm forgets the stage.** npm keeps no record of a staged version once it is approved, so the next check had nothing to compare and refused. shipsecure-mcp now remembers the checksum when it stages the package and checks what npm serves against it.
- **The public docs commit names its release** even when the release tag was re-made on a later commit.
- **The docs say how to update**, and the public repository holds the documentation only; the package is on npm.

## [0.1.0] - 2026-11-10

### Added

- **Guard any git repository, in any language.** `secret_scan` finds credentials in the files and in every commit on every branch and tag, masked, with the commit that added each one and what to rotate. `vuln_scan` reads Python, Go, Rust, Ruby, PHP and .NET lockfiles besides npm, through OSV.dev and Snyk. A repository with no npm package can be a guard-only project: the scans, hooks and repository checks work as usual and the release tools stay out of the way.
- **The first public release: an MCP server and agent skill that also ships npm packages from GitHub securely, with 30 tools.** It covers the patch cycle (Snyk and npm audit scans, fixes in a worktree, Dependabot updates with a supply-chain review, a gate on GitHub Actions or in a clean local checkout), ship day (preflight, the release commit, tags and GitHub Releases, the npm publish, the public docs sync and a six-artifact check), development on feature branches that ship only once you approve them, and scheduled releases with a daily check.
- **Nothing private leaves the machine.** Every line bound for a public repository is scanned for private data, every file npm would publish is scanned for credentials, and the package is checked for environment files, keys, `.npmrc`, git data and source maps that would expose a private repository's source. A git pre-push check and a Claude Code hook keep credentials out of pushes and tracked files.
- **Releases you can audit.** Every GitHub Release carries a CycloneDX SBOM of the runtime dependencies and a verification report: the commit, what verified it, the scan totals, the SBOM's SHA-256 and how npm got the version.
- **No npm token needed.** Trusted publishing is the default. Without GitHub Actions, staged publishing stages the package from your computer and hands you one-tap links: an npm sign-in at the start, and an approval per package that you confirm with 2FA.
- **One checklist, start to finish.** Say "ship it" and the agent runs every step, reads each dry run itself, and reports one checklist. It stops only when something is unexpected.
- **A Snyk account is needed for the default scanner.** The Snyk CLI runs only when signed in, and the setup wizard signs you in through your browser (a free account works). Without one, `snyk.mode` `auto` or `off` scans with OSV.dev and npm audit instead.
- **A brand-new public repository takes its first commit from the public sync**, with the released files only and none of the source repository's history.
- **Works with Claude Code and ChatGPT (formerly Codex)**, on macOS, Windows and Linux, with the system credential store on each.
