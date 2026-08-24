<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# vssh status

Show the SSH credentials vSSH has loaded and check the connection to SSH Manager. It lists the certificates in the OpenSSH agent, with their identities (principals), roles (templates), and time left before expiry, then pings the configured service URL.

Aliases: `st`

```bash
vssh status
```

Use it to confirm you are logged in, to see how long your current certificate is valid, and to verify the service is reachable.

## Related pages

- [login](Command-login)
- [logout](Command-logout)
