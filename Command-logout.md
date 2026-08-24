<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Compatible with TPP 23.1+](https://img.shields.io/badge/Compatibility-TPP%2023.1+-f9a90c)
<!-- HEADER END -->

# vssh logout

Remove SSH credentials that vSSH issued from disk and from the running OpenSSH agent.

Aliases: `lo`

```
vssh logout
```

This command takes no flags of its own. Use it to clear credentials at the end of a session or when you switch identities.

## Example

```bash
vssh logout
```

## Related pages

- [login](Command-login)
- [status](Command-status)
