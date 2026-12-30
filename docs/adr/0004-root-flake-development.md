---
status: accepted
---

# Expose development tools through root flakes

Expose each repo's development shell, formatter, and checks through its root `flake.nix`, including the policy repository. This gives consistent native Nix commands and root direnv activation, while accepting that declared development inputs in a plain flake enter the lock graphs of consumers (flake-parts repos can isolate them in a development partition). Repo-local functions and modules may supply the implementation; using a repo as a dependency does not automatically activate or merge its development shell.
