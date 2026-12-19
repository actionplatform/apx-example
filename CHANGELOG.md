# Changelog

## v0.3.4 — 2026-12-19

### Features
- **target:** receive the workload environment (#32) (#33)

### CI
- skip duplicated test jobs on release branches (#29) (#31)
- publish to PyPI when a release tag is pushed (#28) (#30)

## v0.3.3 — 2026-12-16

### Bug Fixes
- align the platform.toml scope with the hosted platform (#25) (#26)
- import logging from action_platform.runtime.logging

### Docs
- reference apx-aws instead of apx-aws-lambda (#21) (#22)
- **agents:** forbid AI references (#19) (#20)

### Chores
- **platform:** declare scopes and the deploy target (#23)
- **release:** 0.3.2 (#17)

## v0.3.2 — 2026-11-29

### Bug Fixes
- logging is imported from `action_platform.runtime.logging`, the supported path; `action_platform.logging` is removed in the next action-platform minor

## v0.3.1 — 2026-11-28

### Documentation
- **readme:** the README leads with what the plugin does, how to install it and where it fits in Action Platform (#12)

## v0.3.0 — 2026-09-27

### Features
- the template shows one ABC per responsibility, a fake and a live suite

### Bug Fixes
- **tests:** import the matrix from scaffold.catalog

### Docs
- **spec:** the Plugin snippet as ruff formats it
- SPEC.md, AGENTS.md, the create-plugin skill and manifests for Claude Code, Codex and Cursor

### Tests
- make tests a package so test_target imports the fake

## v0.2.0 — 2026-09-19

### Features
- **target:** the template shows a DeployTarget with readiness
- tools read and write the plugin's options store

## v0.1.0 — 2026-09-15

### Features
- template plugin — tool, command, overlay, release strategy, replaced slot, hooks

### Refactoring
- package apx-example, tools as example_<name>
- overlay as plain files, no cookiecutter

### CI
- explicit ruff rule set
- publish to PyPI on release with trusted publishing; code quality on pull requests
