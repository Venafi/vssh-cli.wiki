<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# Tutorial: machine identity for apps and hosts

Goal: issue an SSH certificate to a service account or host, deploy it, use it to connect, and keep it renewed automatically.

Unlike interactive login, a machine has no agent and no person at the keyboard. The certificate and its private key are written to disk, owned by the service account, and renewed on a schedule.

## On the SSH Manager side

An administrator sets these up once:

- An issuance template for machine identities, for example `Hosts - Deploy`, with the principals the service account is allowed to use and a validity that suits your renewal schedule.
- The certificate authority the template signs with.
- The way the machine will authenticate to request the certificate: JWT federation for a pipeline, or an access token for a standalone host.

Note the template name and the service URL.

## Step 1: enroll the certificate

Run this as, or on behalf of, the service account. It generates a key locally and writes the key and certificate to disk.

```bash
vssh certificate enroll svc-app \
  --url https://tpp.example.com \
  --template "Hosts - Deploy" \
  --key-algorithm ed25519 \
  --out-file /etc/ssh/svc_app_key \
  --owner svc-app:svc-app \
  --create-ssh-config
```

This writes:

- `/etc/ssh/svc_app_key` (private key)
- `/etc/ssh/svc_app_key.pub` (public key)
- `/etc/ssh/svc_app_key-cert.pub` (certificate)
- an SSH client config file (from `--create-ssh-config`)

`--owner` sets the file owner so the service account can read its own key. See [certificate](Command-certificate).

## Step 2: use the certificate

Point ssh at the key. ssh reads the matching `-cert.pub` file automatically.

```bash
ssh -i /etc/ssh/svc_app_key deploy@target.example.com
```

If you generated a client config with `--create-ssh-config`, reference it instead:

```bash
ssh -F /etc/ssh/ssh_config deploy@target.example.com
```

The target host must already trust the CA. See [SSH server administration](Guide-SSH-server-administration).

## Step 3: renew automatically

A machine certificate should renew before it expires, without anyone watching. `certificate renew` checks remaining validity first, so it is safe to run often, and it exits with code `5` when renewal is not due.

Create `/usr/local/bin/renew-svc-app.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

vssh certificate renew /etc/ssh/svc_app_key-cert.pub \
  --url https://tpp.example.com \
  --expires-in 30d \
  --execute "systemctl reload app.service" \
  --no-prompt

rc=$?
[ "$rc" -eq 5 ] && exit 0   # not due yet
exit "$rc"
```

`--execute` runs only after a successful renewal, so the service reloads only when the certificate actually changed. Schedule it with cron or a systemd timer:

```
# /etc/cron.d/svc-app-cert
0 * * * * svc-app /usr/local/bin/renew-svc-app.sh >> /var/log/svc-app-cert.log 2>&1
```

## What you achieved

- The service account has its own identity, separate from any person.
- The private key stays on the host, owned by the service account.
- The certificate renews itself and reloads the service only when it changes.

## Related pages

- [Enrolling an SSH certificate for an application or host](Enrolling-an-SSH-certificate-for-an-application-or-host)
- [Renewing an SSH certificate](Renewing-an-SSH-certificate)
- [certificate](Command-certificate)
- [CI/CD automation](Guide-CI-CD-automation)
