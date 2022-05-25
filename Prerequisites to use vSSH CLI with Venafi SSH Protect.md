<!-- HEADER BEGIN-->
<img src="https://raw.githubusercontent.com/Venafi/vssh-cli/master/.github/images/Venafi_LOGO_OrangeWhite_rgb_f.svg#gh-dark-mode-only" width="200px">

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)  
_To report a problem or share an idea, use **[Issues](../issues)**; and if you have a suggestion for fixing the issue, please include those details, too.
Got questions or want to discuss something with our team? **[Join us on Slack](https://join.slack.com/t/venafi-integrations/shared_invite/zt-i8fwc379-kDJlmzU8OiIQOJFSwiA~dg)**!_
<!-- HEADER END-->

# Prerequisites to use vSSH CLI with Venafi SSH Protect

1. A user account that has been granted to acquire an authentication tokens for WebSDK access with "ssh:manage" scope
2. Properly configured SSH certificate issuance template in Venafi SSH Protect:
    - Issuance restrictions applied to the template compliant with the organizational policies
    - Permissions (View & Create) to the template set to allow only desired users and groups to use it
    - When you want to use vSSH CLI to get credentials for interactive SSH access (i.e., `vssh login` operation) you need to configure the template with the following:
        - The default values of all certificate fields are set to be automatically populated by Venafi SSH Protect
        - Allow API clients to receive issued certificates in response to their enrollment requests

# Next steps
- [Working with configuration profiles](Working-with-configuration-profiles)
- [Installing or updating to the latest version](Installing-or-updating-to-the-latest-version)