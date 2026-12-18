# Security

## Report a problem

This repository is public. To report a vulnerability, use GitHub's private reporting:
[Report a vulnerability](https://github.com/justwordsai/justai/security/advisories/new). Do not
open a public issue, and do not include a credential, a token or customer data in the report.

JustAI staff can also post in `#software-security` on Slack.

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

JustAI's security practices and standards live in an internal repository,
`justwordsai/just-security`. Staff should read its `practices/` folder before changing code that
authenticates a caller, touches tenant-owned data, stores a credential or returns an error.
