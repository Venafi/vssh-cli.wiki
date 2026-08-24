<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# vssh openssh

Inspect and configure the local OpenSSH server and check the OpenSSH agent. These commands act on the machine you run them on, not on SSH Manager.

Aliases: `o`

Persistent flag:

| Flag | Default | Description |
| --- | --- | --- |
| `--config-file` | platform default | Path to the OpenSSH configuration file to read or edit. |

Subcommands:

- [`server show`](#vssh-openssh-server-show)
- [`server configure`](#vssh-openssh-server-configure)
- [`agent status`](#vssh-openssh-agent-status)

---

## vssh openssh server show

Show the current OpenSSH server trust configuration: the config file and its owner, the `TrustedUserCAKeys` file and the fingerprints of the CA keys it contains, the `AuthorizedPrincipals` settings, host keys, and host certificates. It also prints warnings, for example if you are not running as root and cannot read every file.

Aliases: `s`

```bash
vssh openssh server show
```

Use this to confirm a host trusts the right CA before and after you change it.

---

## vssh openssh server configure

Configure the OpenSSH server to trust certificates issued by SSH Manager. It retrieves the CA public keys for the given templates, writes them to a `TrustedUserCAKeys` file, points `sshd_config` at that file, validates the change, and optionally restarts sshd.

Aliases: `c`, `conf`

> **Note:** This command must run as root and is not supported on Windows. It is an advanced command and is hidden from the top-level help.

```
vssh openssh server configure [flags]
```

| Flag | Default | Description |
| --- | --- | --- |
| `--template` | `*` | Template names whose CA keys to trust. Repeatable and comma-separated. |
| `--ca-keys-file` | `trusted_user_ca_keys` | Name of the file that stores the retrieved CA keys. A relative name is placed in the default sshd directory. |
| `-c`, `--ca-keys-configure-mode` | `append` | `append` adds the new CA keys to the existing ones. `overwrite` is not currently supported. |
| `--restart-sshd` | `ask` | Whether to restart the SSH daemon after a successful change: `ask`, `yes`, or `no`. |

Before it writes anything, the command shows the resulting list of CA keys and asks for confirmation (unless `--no-prompt` is set). It writes to a temporary file and test-applies the config first, so a bad change does not break sshd.

### Example

```bash
sudo vssh openssh server configure \
  --url https://tpp.example.com \
  --template "Users - Web Admins" \
  --restart-sshd ask
```

If you cannot run this command (for example on Windows, or without root), retrieve the CA key with [`service ca retrieve`](Command-service) and edit `sshd_config` by hand. See [Configure OpenSSH server for client authentication](Configure-OpenSSH-server-for-client-authentication).

---

## vssh openssh agent status

Show the status of the OpenSSH authentication agent (whether it is running and reachable).

Aliases: `a` (for `agent`), `s` (for `status`)

```bash
vssh openssh agent status
```

See [OpenSSH authentication agent](OpenSSH-authentication-agent) for how to start the agent on each platform.

## Related pages

- [SSH server administration](Guide-SSH-server-administration)
- [Configure OpenSSH server for client authentication](Configure-OpenSSH-server-for-client-authentication)
- [OpenSSH authentication agent](OpenSSH-authentication-agent)
