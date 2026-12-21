# Agent Guidelines (`audio-enforcer`)

- **Verification**: Run the repository test suite before committing. Use Conventional Commits and never chain `git add` and `git commit`.
- **Git Hooks (Mandatory)**: Ensure repo hooks are active (`git config core.hooksPath .githooks`) before committing—especially in fresh, remote, or sandboxed checkouts where Git does not enable `.githooks/` automatically. If hooks cannot run in your environment, manually run `actionlint -ignore 'label .* is unknown' .github/workflows/*.yml` whenever workflow files are edited.
