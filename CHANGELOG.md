# Changelog

## Unreleased

### Changed

- Complete the commands of a suggestion per run

DidCommand takes a completing function as an option of exec
colorizeSuggestion and unfinishedPublishMessage take it, too

## 2.23.0 - 2026-12-14

### Added

- Add the blog post of the ticket

### Changed

- Start a task once the tasks it needs are done

## 2.22.1 - 2026-12-07

### Changed

- Run RepoLock without dart:io's pid and random access
- Read the environment of GgRc from the delegate

## 2.22.0 - 2026-12-02

## 2.21.0 - 2026-12-02

### Changed

- Upgrade the SDK, the dependencies and the DNA
- Upgrade the SDK and the DNA and run migrate_doc_structure.dart
- Treat the version test next to node-only tests as a file gg owns
- Tell whether a command cluster passed for the current state
- Build a bridge without a prebuild that only runs the tests, and do not count a success recorded while the checks were switched off
- Run the checks again once they are switched back on

## 2.20.0 - 2026-11-15

### Added

- Add the blog post about the majorVersions default

### Changed

- Default do.upgrade.deps.majorVersions to false

## 2.19.0 - 2026-11-14

### Added

- Add GgRc.formerBuiltInDefaults: an untouched ~/.gg_rc of an older gg gets the current defaults
- Add a blog post on the transitive default

### Changed

- Leave do.add.transitive off by default

## 2.18.0 - 2026-11-14

### Added

- Add runInParallel: tasks at once, logged in order
- Add the blog post and describe parallel runs

## 2.17.0 - 2026-11-12

### Added

- Add per-repo settings in .gg/gg_rc.jsonc
- Add blog post and README section for gg_rc.jsonc
- Add GgRc.read, which never creates the file

### Changed

- Rename the settings file to .gg/gg_rc.jsonc
- Rename GgRc to RepoGgRc and document read
- Read ~/.gg_rc and .gg/gg_rc with one GgRc class

## 2.16.1 - 2026-11-06

### Changed

- Tighten dependencies

## 2.16.0 - 2026-10-30

### Changed

- Count the files a DNA run generates as gg's own in its commit, so a repo with nothing but DNA updates is skipped on publish

## 2.15.1 - 2026-10-29

### Changed

- Count pub workspace changes in gg commits as work

## 2.15.0 - 2026-10-29

### Changed

- Edit commit messages, merge messages and version increments of all repos in one JSON file in VS Code

## 2.14.0 - 2026-10-19

### Changed

- Take the prompts from gg_interact

## 2.13.1 - 2026-10-16

### Changed

- Show no default hint in an input prompt without a default value

## 2.13.0 - 2026-10-14

### Changed

- Count dependency changes in gg commits as work and let system commits keep foreign changes

## 2.12.1 - 2026-10-06

### Changed

- Merge main
- Upgrade_dependencies

## 2.12.0 - 2026-10-06

### Removed

- Remove the 60-character limit of the commit message's first line

## 2.11.2 - 2026-10-06

### Changed

- Make the npm login error short and actionable: registry, directory, login command

## 2.11.1 - 2026-10-06

### Changed

- Upgrade dependencies

## 2.11.0 - 2026-10-04

### Added

- `ContributedCommits` tells gg's own bookkeeping from manual work in the
commits a ticket contributes — one predicate for `gg do commit` and
`PublishSkipCheck`, moved out of the latter so the two cannot drift apart

## 2.10.0 - 2026-09-30

### Changed

- Keep the merge message and version increment for gg do publish --continue

## 2.9.3 - 2026-09-30

### Changed

- Place generated TypeScript version files where hybrid packages keep their TypeScript, and skip them for hybrids without TypeScript

## 2.9.2 - 2026-09-30

### Changed

- Name generated TypeScript version tests *.spec.ts instead of *.test.ts

## 2.9.1 - 2026-09-28

## 2.9.0 - 2026-09-23

### Changed

- Diagnose the pnpm version split behind a failing npm login

## 2.8.1 - 2026-09-22

### Changed

- "Quiet
- "Tighten

## 2.8.0 - 2026-09-14

### Changed

- Select prompts show the question in yellow, the cursor in dark gray, the option under it in blue and every other option in white; `input` prompts use the same theme
- The prompt theme removes the colors a caller puts into a question or an option and keeps bold, italic and underline
- `VersionSelector` passes its question without colors

## 2.7.0 - 2026-09-11

### Added

- `Checks` runs `NoFutureVersions`: a `CHANGELOG.md` section above the manifest version fails the checks

## 2.6.1 - 2026-09-09

## 2.6.0 - 2026-09-02

### Changed

- Install the dna_ggsuite DNA

## 2.5.1 - 2026-09-01

### Changed

- Use ggwsm in pipelines

### Fixed

- Fix Windows-specific test failures that blocked the review

## 2.5.0 - 2026-08-14

### Fixed

- Cleanup copy right headers. Update to dart 3.13. Auto fixes.
- Cleanup copy right headers. Update to dart 3.13. Auto fixes. Setup quick-check pipeline.

## 2.4.2 - 2026-08-13

### Changed

- `Pana` runs only for a package that already had a full release cycle: a
version on pub.dev **and** a git version tag for exactly that version. A first
publish has neither — pana then fails on the repository verification, because
the package never reached the default branch — so pana is skipped with
»Skipping pana (not on pub.dev yet)« or »Skipping pana (no git tag <version>)«
instead of blocking `can publish`.

## 2.4.1 - 2026-08-11

### Added

- `GgPrompts.current` draws every interactive prompt of the gg suite. Its
default is chosen by a conditional import: `package:interact` where
`dart:ffi` exists, and an implementation that refuses with an actionable
message where it does not — `package:interact` reaches `dart:ffi` and
breaks a Wasm build outright.

### Changed

- The message editor theme moved here from `gg_multi_core`, next to the
prompts it styles.
- "First javascript implementation"
- Fix shell changes

## 2.4.0 - 2026-08-10

### Added

- `CommitMessage`, `RepoPublishConfig` and `PublishState` — the answers and the run state of a publish, split into `.gg/publish_config.json` and `.gg/publish_state.json`
- `loadRepoPublishFiles` reads the new files and falls back to a legacy `gg-publish.json`
- `VersionSelector.selectIncrement` takes a `preselect`, so a recorded answer becomes the pre-selected default instead of a skipped question

### Changed

- `do configure-publish` writes the two new files and asks every question again, pre-filled
- `PublishConfig` is read-only legacy now, bridged by `legacySplit`

## 2.3.2 - 2026-08-10

### Fixed

- Various log and color fixes across the gg command output

## 2.3.1 - 2026-08-10

### Removed

- Merge .ticket with ticket.json. Remove usage of .ticket

## 2.3.0 - 2026-08-09

### Changed

- Improve commit behavior
- Move gg commit conventions from gg_git to gg_one_core
- Answer gg did publish from git tags instead of a marker
- Record the doCommit state in system commits again

## 2.2.0 - 2026-08-09

### Changed

- Documentation: the publish flow merges into the main branch before it
uploads to the registries, and the workspace-wiring backups
(`pubspec_overrides.yaml` / `pnpm-workspace.yaml`) are restored by the
publish flow itself once the feature branch is checked out again — not by
the multi-repo flow after the merge.
- Merge in main before publishing

## 2.1.0 - 2026-08-09

### Added

- `writablePublishSteps` and `publishRegistryStep(target)` — the registry
upload is tracked **per registry** (`publish_registry_pub_dev`,
`publish_registry_npm`), so a run whose pub.dev upload succeeded before npm
failed resumes at npm alone.

### Changed

- `allowedPublishSteps` still accepts the old single `publish_registry` marker
when *reading* a leftover file, so a `--continue` across a gg upgrade resumes
instead of crashing, and `hasLegacyRegistryStep` reports it. It is never
written again, and it is deliberately not translated into the two new markers:
a hybrid could only ever have reached npm back then, so "both done" would
permanently skip pub.dev and "neither done" would re-upload to npm. The publish
flow re-asks each registry instead — a lookup it performs anyway.
- `Pana` runs for a hybrid that publishes to pub.dev. Its publish target used
to read `npm`, so pana was skipped for it entirely.
- `NpmLoggedIn` applies to every package that publishes to npm, including a
hybrid, and delegates the registry resolution to gg_lang's
`NpmRegistryResolver` — the same one the publish flow uses for its status urls.
- Allow to publish hybrid packages

## 2.0.1 - 2026-08-08

### Changed

- A project that ships no TypeScript sources — a hybrid whose
`package.json` exists to publish a payload to npm, with no
`tsconfig.json` — is no longer held to the TypeScript toolchain:
- `analyze` skips instead of falling back to `tsc --noEmit`, which
demanded a `typescript` devDependency for a compiler with nothing to
read.
- `package-json-scripts` requires only `test`, not `build` and `lint`.
- The publish-lifecycle script must reach `test` — via `build` where
there is one, directly otherwise. The point of the chain is that
publishing never skips the tests, not that a build step exists.
- Support npm packages without typescript

## 2.0.0 - 2026-08-08

### Changed

- Allow to pass custom options to exec of dir commands.

## 1.0.1 - 2026-08-05

### Added

- Kernel, checks and publish configuration of the gg_one tool family, extracted from gg_one: `GgState`, `CommandCluster`, `DidCommand`, the check commands with `Analyzer`/`Formatter`/`Checks`, and the `.gg/gg-publish.json` handling around `PublishConfig` and `DoConfigurePublish`.
- Add the missing example to each new package

### Changed

- Split gg_one into gg_one_core, gg_one_commit, gg_one_merge and gg_one_do_publish
- Port the .gg/gg.json ignore guard from gg_one main into gg_one_core
