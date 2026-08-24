<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# Enrolling an SSH certificate for an application or host

`vssh certificate enroll` requests a certificate for a service account or host and writes the key and certificate to disk. Unlike [login](Command-login), which loads a credential into your agent for interactive use, enrollment produces files a service or host can read on its own.

For the full command reference, see [certificate](Command-certificate). For the end-to-end setup including renewal, see [Machine identity for apps and hosts](Tutorial-Machine-identity-for-apps-and-hosts).

## Before you start

- You know the service URL and the issuance template for machine identities.
- You know which principals the service account is allowed to use.
- You can write to the target directory as the right owner.

## Enroll

Generate a key locally and write the credential to disk:

```bash
vssh certificate enroll svc-app \
  --url https://tpp.example.com \
  --template "Hosts - Deploy" \
  --key-algorithm ed25519 \
  --out-file /etc/ssh/svc_app_key \
  --owner svc-app:svc-app
```

This writes:

- `/etc/ssh/svc_app_key` (private key)
- `/etc/ssh/svc_app_key.pub` (public key)
- `/etc/ssh/svc_app_key-cert.pub` (certificate)

The positional `svc-app` sets the principal. You can list several (`svc-app,deploy`) or repeat `--principal`.

## Generate a client config

Add `--create-ssh-config` to write an SSH client config alongside the key:

```bash
vssh certificate enroll svc-app \
  --template "Hosts - Deploy" \
  --out-file /etc/ssh/svc_app_key \
  --create-ssh-config
```

## Restrict the certificate

Narrow what the credential can do at enrollment. See [Securing SSH access](Guide-Securing-SSH-access).

```bash
vssh certificate enroll deploy \
  --template "Hosts - Deploy" \
  --source-address 10.0.0.0/24 \
  --force-command "/usr/local/bin/deploy-only" \
  --validity 24h
```

## Use the certificate

Point ssh at the private key. ssh reads the matching `-cert.pub` automatically:

```bash
ssh -i /etc/ssh/svc_app_key deploy@target.example.com
```

The target host must trust the CA. See [SSH server administration](Guide-SSH-server-administration).

## Keep it renewed

Machine certificates should renew before they expire. See [Renewing an SSH certificate](Renewing-an-SSH-certificate).

## Related pages

- [certificate](Command-certificate)
- [Renewing an SSH certificate](Renewing-an-SSH-certificate)
- [Machine identity for apps and hosts](Tutorial-Machine-identity-for-apps-and-hosts)
- [Securing SSH access](Guide-Securing-SSH-access)
