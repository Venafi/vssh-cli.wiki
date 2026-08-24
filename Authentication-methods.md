<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# Authentication methods

Every vSSH command that talks to SSH Manager needs an access token. vSSH obtains one for you based on the `--auth` flag, uses it for the command, and then revokes it. This page explains each method and when to use it.

## Choosing a method

| Method | `--auth` value | Best for |
| --- | --- | --- |
| Automatic | `auto` (default) | Everyday use. vSSH asks the server which methods are enabled and picks one. |
| Username and password | `userpass` | Interactive use when SSO is not configured. |
| Browser (SSO) | `browser` | Interactive use with single sign-on and MFA. |
| JWT federation | `jwt` | CI/CD and other automation, with no static secret. |
| Access token | (any, with `--token`) | Scripts and short-lived automation that reuse a token. |

Two settings apply to all of them:

- `--client-id` (default `vssh-cli`) is the OAuth client that SSH Manager recognizes.
- `--scope` (default `ssh:manage`) is the permission the token is granted. Request the smallest scope that the task needs.

## auto

`auto` is the default. vSSH queries SSH Manager for the enabled authentication methods and uses one, preferring password authentication when it is available and falling back to browser SSO. Use it unless you have a reason to force a specific method.

```bash
vssh login
```

## userpass

Authenticate with a username and password.

```bash
vssh login --auth userpass --user alice
? Enter password for user alice: ************
```

The username comes from `--user`, then the profile, then the current OS user. If you do not pass a password, vSSH prompts for it. Do not put a password on the command line.

## browser (SSO)

Authenticate through your identity provider in a browser, using the OAuth 2.0 device-code flow. vSSH opens the browser and shows a one-time code, and you complete sign-in (including MFA) there. This keeps credentials with the identity provider and out of the terminal.

```bash
vssh login --auth browser
```

Use `--browser` to control which browser opens.

## jwt (federation for CI/CD)

Exchange a JWT issued by an external identity provider for an SSH Manager access token. This is the recommended method for pipelines, because the pipeline already has a short-lived, verifiable identity token and there is no long-lived secret to store.

vSSH reads the JWT from, in order:

1. `VSSH_JWT` environment variable (preferred).
2. `--jwt-file` (a file containing the JWT).
3. `--jwt` (the value on the command line, hidden and insecure).

```bash
# GitLab CI exposes a job token as CI_JOB_JWT
VSSH_JWT=$CI_JOB_JWT vssh certificate enroll svc-account1 \
  --auth jwt \
  --url https://tpp.example.com
```

vSSH checks the JWT format and claims locally, logs only non-sensitive metadata, and sends it to SSH Manager, which remains the authority that validates and accepts it. See [CI/CD automation](Guide-CI-CD-automation) for full pipeline examples.

## Access token (--token)

If you already have an access token, pass it directly. vSSH uses it as-is and does not revoke it, because you own its lifecycle.

```bash
export VSSH_TOKEN=$(vssh service token obtain --no-prompt)
vssh certificate enroll svc-account1
```

Get a token with [`vssh service token obtain`](Command-service), store it in a profile with `--store-to-profile`, and revoke it with [`vssh service token revoke`](Command-service).

## Token lifecycle

Understanding when a token is revoked matters for both security and automation.

- When vSSH mints a token to run a command (`auto`, `userpass`, `browser`, or `jwt`), it revokes that token when the command finishes. Nothing long-lived is left behind.
- When you supply a token yourself with `--token` or `VSSH_TOKEN`, vSSH does not revoke it. You control it.
- `vssh service token obtain` deliberately keeps its token so you can reuse or store it. Revoke it yourself with `vssh service token revoke`.

> **Security note:** Prefer `browser` for people and `jwt` for machines. Both avoid storing a reusable secret. When you must use a token, scope it narrowly, store it in a protected profile or secret store, and revoke it as soon as it is no longer needed.

## Related pages

- [Command reference](Command-reference)
- [Working with configuration profiles](Working-with-configuration-profiles)
- [Securing SSH access](Guide-Securing-SSH-access)
- [CI/CD automation](Guide-CI-CD-automation)
