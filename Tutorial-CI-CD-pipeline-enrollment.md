<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Compatible with TPP 23.1+](https://img.shields.io/badge/Compatibility-TPP%2023.1+-f9a90c)
<!-- HEADER END -->

# Tutorial: CI/CD pipeline enrollment

Goal: get an SSH certificate inside a pipeline job with no static secret stored anywhere. The job proves its identity with a JWT the CI system issues, exchanges it for a short-lived access token, enrolls a certificate, uses it, and exits. The token is revoked when the command finishes.

## On the SSH Manager side

An administrator sets these up once:

- Trust for your CI system's identity provider, so SSH Manager accepts JWTs it issues (GitLab job tokens, GitHub Actions OIDC, or another OIDC provider).
- An issuance template for the pipeline's service account, for example `Pipelines - Deploy`, with the allowed principals.

Note the service URL and the audience value the identity provider must put in the JWT, usually the service URL.

## How the identity flow works

1. The CI system issues a JWT that identifies the job.
2. vSSH sends the JWT to SSH Manager with `--auth jwt`.
3. SSH Manager validates it against the trusted identity provider and returns a short-lived access token.
4. vSSH enrolls the certificate, then revokes the token when it exits.

No secret is stored in the repository or the CI configuration. See [Authentication methods](Authentication-methods).

## GitLab CI

GitLab can inject an ID token into an environment variable. Name it `VSSH_JWT` and vSSH picks it up automatically.

```yaml
enroll-and-deploy:
  image: alpine:latest
  id_tokens:
    VSSH_JWT:
      aud: https://tpp.example.com
  script:
    - apk add --no-cache curl bash openssh-client unzip
    - curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o vssh.zip && unzip -o vssh.zip && install -m 0755 vssh /usr/local/bin/vssh
    - >
      vssh certificate enroll svc-deploy
      --auth jwt
      --url https://tpp.example.com
      --template "Pipelines - Deploy"
      --out-file ./deploy_key
      --no-prompt --log-format json
    - ssh -i ./deploy_key deploy@app.example.com "/usr/local/bin/deploy"
```

## GitHub Actions

GitHub Actions exposes an OIDC endpoint. Request a token for the right audience and hand it to vSSH.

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
            --template "Pipelines - Deploy" \
            --out-file ./deploy_key --no-prompt --log-format json
      - name: Deploy
        run: ssh -i ./deploy_key deploy@app.example.com "/usr/local/bin/deploy"
```

## Handle the exit code

The job should stop on an authentication or enrollment failure. Branch on the exit code rather than parsing text:

```bash
vssh certificate enroll svc-deploy --auth jwt --no-prompt
case $? in
  0) echo "Enrolled" ;;
  3) echo "Authentication failed"; exit 3 ;;
  *) echo "Failed"; exit 1 ;;
esac
```

See [Understanding return codes](Understanding-return-codes-from-the-vSSH-CLI).

## What you achieved

- The pipeline holds no long-lived SSH key or password.
- Each job proves its own identity and gets a certificate scoped to that run.
- The access token is revoked when the job finishes.

## Related pages

- [CI/CD automation](Guide-CI-CD-automation)
- [Authentication methods](Authentication-methods)
- [certificate](Command-certificate)
- [Understanding return codes](Understanding-return-codes-from-the-vSSH-CLI)
