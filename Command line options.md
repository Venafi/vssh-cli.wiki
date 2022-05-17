<!-- HEADER BEGIN-->
<img src="https://raw.githubusercontent.com/Venafi/vssh-cli/master/.github/images/Venafi_LOGO_OrangeWhite_rgb_f.svg#gh-dark-mode-only" width="200px">

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)  
_To report a problem or share an idea, use **[Issues](../issues)**; and if you have a suggestion for fixing the issue, please include those details, too.
Got questions or want to discuss something with our team? **[Join us on Slack](https://join.slack.com/t/venafi-integrations/shared_invite/zt-i8fwc379-kDJlmzU8OiIQOJFSwiA~dg)**!_
<!-- HEADER END-->

# Command line options
In the vSSH CLI, command line options are global parameters you can use to override the default configuration settings, any corresponding profile setting, or environment variable setting for that single command. You can't use command line options to directly specify credentials, although you can specify which profile to use.

## How to use command line options
Most command line options are simple strings, such as the profile name `my_profile` in the following example:
```bash
$ vssh login --profile my_profile
```
Each option that takes an argument requires a space separating the argument from the option name. If the argument value is a string that contains a space, you must use quotation marks around the argument.

## Global command line options
In the vSSH CLI you can use the following command line options to override the default configuration settings, any corresponding profile setting, or environment variable setting for that single command.

The following parameters apply to the `login`, `certificate enroll`, `certificate renew`, and `service ca retrieve` actions:

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Parameters&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description                                                  |
| ------------------- | ------------------------------------------------------------ |
| `-p`, `--profile`   | Use to specify the name of the configuration profile to use. Configuration profiles can contain connection information. You can use the command `vssh profile list` to list all available profiles.|
| `-u`, `--url`       | URL of the Venafi SSH Protect API service.<br/>Example: `--url https://tpp.venafi.example.com ` |
| `--no-prompt`       | Use to disable user prompts. If you disable the prompts and you enter incorrect information, an error is displayed.  This option is useful with scripting. |
| `--user`            | Use to specify username required to authenticate to Venafi SSH Protect. If not specified, the current user name is used |
| `--client-id`       | Use to specify Client ID to be used for authentication to Venafi SSH Protect. Default is `vssh-cli`. |
| `--scope`           | Use to specify the scope which will be used when requesting a token from Venafi SSH Protect. Default is `ssh:manage` |
| `-t`, `--token`     | Use to specify an authorization token to be used instead of username and password for authentication to Venafi SSH Protect. This option is useful with scripting. |
| `-a`, `--auth`        |  Use to specify method to be used for authentication to Venafi SSH Protect. You can specify 'auto', 'userpass, or 'browser'. |
| `--ca-cert`    | Use to specify a file with PEM formatted certificates to be used as trust anchors when communicating with Venafi SSH Protect. If not specified, the system CA certificates are used.<br/>Example: `--ca-cert /path-to/bundle.pem` |
| `--ca-dir`    | Use to specify a directory with with PEM formatted certificates to be used as trust anchors when communicating with Venafi SSH Protect. If not specified, the system CA certificates are used.<br/>Example: `--ca-dir /path-to/my-ca/` |

# Environment Variables

As an alternative to passing parameters you can use environment variables. You have to use prefix `VSSH_` and the name of the parameter that you want to specify. Examples `VSSH_PROFILE`, `VSSH_URL`, `VSSH_TEMPLATE`, etc.