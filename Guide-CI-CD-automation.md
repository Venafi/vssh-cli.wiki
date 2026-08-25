<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Compatible with TPP 23.1+](https://img.shields.io/badge/Compatibility-TPP%2023.1+-f9a90c)
<!-- HEADER END -->

# CI/CD automation

This guide is for DevOps and platform teams running vSSH without a person at the keyboard: pipelines, cron jobs, and configuration management. It covers non-interactive authentication, scripting, and automated renewal.

## Principles for automation

- Do not store static secrets. Use JWT federation so the pipeline's own identity token is exchanged for a short-lived access token.
- Turn off prompts with `--no-prompt` so a missing value fails fast instead of hanging.
- Use `--log-format json` when a machine reads the output.
- Check the exit code and act on it. See [Understanding return codes](Understanding-return-codes-from-the-vSSH-CLI).

## Authenticate without a password

### JWT federation (preferred)

Most CI systems issue a signed JWT that identifies the running job. Pass it to vSSH and exchange it for an access token. Nothing long-lived is stored.

```bash
VSSH_JWT=$CI_JOB_JWT vssh certificate enroll svc-deploy \
  --auth jwt \
  --url https://tpp.example.com \
  --no-prompt
```

vSSH reads the JWT from `VSSH_JWT`, then `--jwt-file`, then `--jwt`. Prefer `VSSH_JWT` or `--jwt-file` so the value never appears in a process list. See [Authentication methods](Authentication-methods).

### Reusable access token

When JWT federation is not available, obtain a token once and reuse it for the run.

```bash
export VSSH_TOKEN=$(vssh service token obtain --no-prompt --url https://tpp.example.com)

vssh certificate enroll svc-deploy --no-prompt
# ... more commands ...

vssh service token revoke --token-to-revoke "$VSSH_TOKEN"
```

Always revoke the token at the end of the job.

## GitLab CI

```yaml
enroll-ssh-cert:
  image: alpine:latest
  id_tokens:
    VSSH_JWT:
      aud: https://tpp.example.com
  script:
    - apk add --no-cache curl bash unzip
    - curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o vssh.zip && unzip -o vssh.zip && install -m 0755 vssh /usr/local/bin/vssh
    - >
      vssh certificate enroll svc-deploy
      --auth jwt
      --url https://tpp.example.com
      --out-file ./deploy_key
      --no-prompt --log-format json
    - ssh -i ./deploy_key deploy@app.example.com "/usr/local/bin/deploy"
```

## GitHub Actions

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write   # allows requesting the OIDC token
    steps:
      - name: Install vSSH
        run: |
          curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o vssh.zip
          unzip -o vssh.zip
          sudo install -m 0755 vssh /usr/local/bin/vssh
      - name: Enroll SSH certificate
        run: |
          VSSH_JWT="$(curl -s -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://tpp.example.com" | jq -r '.value')"
          export VSSH_JWT
          vssh certificate enroll svc-deploy \
            --auth jwt --url https://tpp.example.com \
            --out-file ./deploy_key --no-prompt --log-format json
      - name: Deploy
        run: ssh -i ./deploy_key deploy@app.example.com "/usr/local/bin/deploy"
```

## Ansible

Enroll a certificate on a managed host, then use it.

```yaml
- name: Enroll SSH certificate for the service account
  ansible.builtin.command:
    argv:
      - vssh
      - certificate
      - enroll
      - svc-app
      - --auth=jwt
      - --url=https://tpp.example.com
      - --out-file=/etc/ssh/svc_app_key
      - --owner=svc-app:svc-app
      - --no-prompt
  environment:
    VSSH_JWT: "{{ lookup('env', 'CI_JOB_JWT') }}"
  register: enroll
  changed_when: enroll.rc == 0
  failed_when: enroll.rc not in [0]
```

## Handle exit codes

vSSH returns a specific code for each outcome. Branch on it instead of parsing text.

```bash
vssh certificate enroll svc-deploy --auth jwt --no-prompt
case $? in
  0) echo "Enrolled" ;;
  2) echo "Bad arguments"; exit 2 ;;
  3) echo "Authentication failed"; exit 3 ;;
  *) echo "Failed"; exit 1 ;;
esac
```

See [Understanding return codes](Understanding-return-codes-from-the-vSSH-CLI) for the full list.

## Automated renewal

`vssh certificate renew` checks how much validity remains before it contacts the CA, so it is safe to run on a timer. It exits with code `5` when renewal is not due yet, which lets a job tell "renewed" from "nothing to do".

Renewal script (`/usr/local/bin/renew-ssh-cert.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail

CERT=/etc/ssh/svc_app_key-cert.pub

VSSH_JWT="$(fetch-ci-jwt)" \
vssh certificate renew "$CERT" \
  --auth jwt --url https://tpp.example.com \
  --expires-in 30d \
  --execute "systemctl reload app.service" \
  --no-prompt --log-format json

rc=$?
if [ "$rc" -eq 5 ]; then
  echo "Certificate not due for renewal."
  exit 0
fi
exit "$rc"
```

`--execute` runs only after a successful renewal, so the service reloads only when the certificate actually changed.

Run it from a systemd timer or cron:

```
# /etc/cron.d/ssh-cert-renew
0 * * * * root /usr/local/bin/renew-ssh-cert.sh >> /var/log/ssh-cert-renew.log 2>&1
```

## Related pages

- [Authentication methods](Authentication-methods)
- [CI/CD pipeline enrollment tutorial](Tutorial-CI-CD-pipeline-enrollment)
- [certificate](Command-certificate)
- [Understanding return codes](Understanding-return-codes-from-the-vSSH-CLI)
