---
status: accepted
---

# Keep policy checks separate from repo flakes

Each repo owns its root flake, development shell, and lockfiles without importing Nix code or pins from the policy repository. Keep shared requirements and checking code in the policy repository, and invoke its checks from a small GitHub Actions workflow in each repo. This preserves independent development and builds while accepting repeated local configuration and a CI reference to the shared checking implementation.
