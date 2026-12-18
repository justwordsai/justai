# Security

## Report a problem

Post in `#software-security` on Slack, or tell the engineering lead directly. Do not open a public
issue, and do not paste a credential, a token or customer data into the report.

A committed secret is an incident even if the commit is reverted. Rotate the credential first, then
remove it from the code.

## Pre-commit hooks are required

Every clone of this repository must have the pre-commit hooks installed. They scan each commit for
secrets and private keys before it leaves your machine.

```sh
uv tool install pre-commit   # once per machine
pre-commit install           # once per clone
```

- Do not commit with `--no-verify`.
- If a hook flags something that is not a secret, add the finding's fingerprint to
  `.gitleaksignore` with a comment that says why. Do not disable the hook.
- CI runs the same hooks on every pull request.

## Standards

Our security practices, the scanner matrix and the CIS and OWASP mapping live in
[justwordsai/just-security](https://github.com/justwordsai/just-security). Read
[`practices/`](https://github.com/justwordsai/just-security/tree/main/practices) before you change
code that authenticates a caller, touches tenant-owned data, stores a credential or returns an
error.
