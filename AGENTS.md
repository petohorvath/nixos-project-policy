# Agent instructions

Before changing code, documentation, bundled data, or workflows, read [POLICY.md](POLICY.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

For the caller workflow, read [README.md](README.md); for pin bumps or releases, read [docs/releases.md](docs/releases.md).

Complete changes with the relevant behavioral tests and by running the formatter and flake checks exactly as [docs/development.md](docs/development.md#tools-and-checks) writes them; their flags keep the committed `flake.lock` unchanged. Report validation limits explicitly. Migrating another repo to the policy requires a separate user decision; work in this repository does not authorize it.

## Agent skills

Shared agent workflow conventions live in `../meta/docs/agents/` in the devnix-labs workspace (`issue-tracker.md`, `triage-labels.md`, `domain.md`). Repository-specific settings:

- **Issue tracker**: GitHub Issues for `petohorvath/nixos-project-policy`; PRs as a request surface: no.
- **Triage labels**: the five default triage roles (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`).
- **Domain docs**: single-context layout with root [GLOSSARY.md](GLOSSARY.md) and [docs/adr/](docs/adr/).
