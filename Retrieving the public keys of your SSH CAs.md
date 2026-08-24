<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# Retrieving the public keys of your SSH CAs

`vssh service ca retrieve` fetches the public key of the certificate authority for one or more issuance templates. You use it to tell an OpenSSH server which CA to trust for user certificates, or to tell an OpenSSH client which CA signs host certificates.

For the full command reference, see [service](Command-service).

## Print a CA key

Show the CA public key for the server trust file without writing anything:

```bash
vssh service ca retrieve --use-to-configure openssh_server --out-to display
```

## Write a server trust file

Write the CA key in the format an OpenSSH server expects (`TrustedUserCAKeys`):

```bash
vssh service ca retrieve \
  --use-to-configure openssh_server \
  --out-file /etc/ssh/trusted_user_ca_keys \
  --template "Users - Web Admins"
```

Then point `sshd_config` at the file:

```
TrustedUserCAKeys /etc/ssh/trusted_user_ca_keys
```

```bash
sudo sshd -t && sudo systemctl reload sshd
```

On Linux, `vssh openssh server configure` does these steps for you. See [SSH server administration](Guide-SSH-server-administration).

## Produce a client known_hosts entry

To let clients trust host certificates from the CA, write a `known_hosts` line prefixed with `@cert-authority *`:

```bash
vssh service ca retrieve --use-to-configure openssh_client --out-file ~/.ssh/known_hosts
```

## Several templates at once

`--template` is repeatable and comma-separated:

```bash
vssh service ca retrieve \
  --use-to-configure openssh_server \
  --template "Users - Web Admins,Hosts - Deploy" \
  --out-file /etc/ssh/trusted_user_ca_keys
```

> **Note:** With `--no-prompt` you must set `--use-to-configure` and either `--out-to` or `--out-file`, otherwise the command fails.

## Related pages

- [service](Command-service)
- [SSH server administration](Guide-SSH-server-administration)
- [Configure OpenSSH server for client authentication](Configure-OpenSSH-server-for-client-authentication)
