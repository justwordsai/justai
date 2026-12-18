# Agent instructions

## Security

These rules apply to every agent and every person working in this repository. `SECURITY.md` has the
full policy.

- **Pre-commit hooks are required.** Before your first commit in a clone, check that
  `.git/hooks/pre-commit` exists. If it does not, run `pre-commit install` (install the tool with
  `uv tool install pre-commit`).
- **Never commit with `--no-verify`**, and never disable or remove a hook to get a commit through.
  If a hook fails, fix the cause. If it flags something that is not a secret, add the fingerprint
  to `.gitleaksignore` with the reason.
- **Never commit a secret**: no keys, tokens, passwords, connection strings or customer data, in
  code, tests, fixtures, logs or documentation. If you find one already committed, stop and report
  it in `#software-security`; do not only delete it.
- **Follow the security practices** in
  [justwordsai/just-security](https://github.com/justwordsai/just-security/tree/main/practices) when a
  change authenticates a caller, reads or writes tenant-owned data, stores or compares a
  credential, or builds an error response.
