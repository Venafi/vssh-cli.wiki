<!-- HEADER BEGIN-->
<img src="https://raw.githubusercontent.com/Venafi/vssh-cli/master/.github/images/Venafi_LOGO_OrangeWhite_rgb_f.svg#gh-dark-mode-only" width="200px">

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)  
_To report a problem or share an idea, use **[Issues](../issues)**; and if you have a suggestion for fixing the issue, please include those details, too.
Got questions or want to discuss something with our team? **[Join us on Slack](https://join.slack.com/t/venafi-integrations/shared_invite/zt-i8fwc379-kDJlmzU8OiIQOJFSwiA~dg)**!_
<!-- HEADER END-->

# Retrieving the public keys of your SSH CAs

```bash
vssh service ca retrieve --no-prompt --template "Users - Web Admins" --use-to-configure openssh_server --out-file trusted_user_ca_keys.pub
```