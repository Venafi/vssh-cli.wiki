<!-- HEADER BEGIN-->
<img src="https://raw.githubusercontent.com/Venafi/vssh-cli/master/.github/images/Venafi_LOGO_OrangeWhite_rgb_f.svg#gh-dark-mode-only" width="200px">

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)  
_To report a problem or share an idea, use **[Issues](../issues)**; and if you have a suggestion for fixing the issue, please include those details, too.
Got questions or want to discuss something with our team? **[Join us on Slack](https://join.slack.com/t/venafi-integrations/shared_invite/zt-i8fwc379-kDJlmzU8OiIQOJFSwiA~dg)**!_
<!-- HEADER END-->

# vSSH CLI
vSSH CLI is a command line utility designed to simplify generation and enrollment of machine identities for SSH access. System administrators can enroll SSH certificates from Venafi SSH Protect and use them to connect to their infrastructure. vSSH CLI can be used to enroll SSH certificates for applications and hosts.

## Compatibility
vSSH CLI releases are tested using the latest version of [Venafi SSH Protect](https://www.venafi.com/platform/ssh-protect).  General functionality of the
[latest vSSH CLI release](../../releases/latest) should be compatible with Venafi SSH Protect 21.4 or higher.

## Links
Use these to quickly jump to a relevant section:
- Installation of vSSH CLI
    - [Installing or updating to the latest version](Installing_or_updating_to_the_latest_version.md)
    - [Adding vSSH CLI to your OS path](Adding_the_vSSH_CLI_to_your_path.md)
- Initial configuration
    - [Prerequisites to use vSSH CLI with Venafi SSH Protect](Prerequisites_to_use_vSSH_CLI_with_Venafi_SSH_Protect.md)
    - [Working with configuration profiles](Working_with_configuration_profiles.md)
- Using the vSSH CLI
    - [Command line options](Command_line_options.md)
    - [Understanding the return codes from the vSSH CLI](Understanding_return_codes_from_the_vSSH_CLI)
    - [Command reference](Command_reference.md)
 - Tutorials of using vSSH CLI with Venafi SSH Protect
    - [Interactive logins to remote hosts using the `login` command](Enrolling_SSH_certificates_for_interactive_logins_to_remote_hosts.md)
    - [Enrolling SSH certificates for applications or hosts using the `certificate enroll` command](Enrolling_an_SSH_certificate_for_an_application_or_host)
    - [Renewing SSH certificates using the `certificate renew` command](Renewing_an_SSH_certificate.md)

## Short usage examples
This examples apply to the latest version of vSSH CLI, which you can [download here](../releases/latest).

## License

Copyright &copy; Venafi, Inc. All rights reserved.

vSSH CLI is licensed under the Apache License, Version 2.0. See `LICENSE` for the full license text.

Please direct questions/comments to opensource@venafi.com.