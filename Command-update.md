<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# vssh update

Update vSSH CLI to the latest version. The command checks the GitHub releases, downloads the right build for your platform, and replaces the running binary.

Aliases: `up`

```
vssh update [flags]
```

| Flag | Default | Description |
| --- | --- | --- |
| `--owner-repo` | `Venafi/vssh-cli` | The `owner/repository` on GitHub to update from. |
| `--pat` | (none) | GitHub personal access token. Use only when the repository is private. |
| `--pre-release` | `false` | Allow pre-release versions to be installed. Use with caution. |

## Example

```bash
vssh update
```

If vSSH is installed in a location that needs elevated rights (for example `/usr/local/bin`), run the update with the matching permissions.

## Related pages

- [Installing or updating to the latest version](Installing-or-updating-to-the-latest-version)
