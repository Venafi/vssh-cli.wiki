<!-- HEADER BEGIN-->
<img src="https://raw.githubusercontent.com/Venafi/vssh-cli/master/.github/images/Venafi_LOGO_OrangeWhite_rgb_f.svg#gh-dark-mode-only" width="200px">

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)  
_To report a problem or share an idea, use **[Issues](../issues)**; and if you have a suggestion for fixing the issue, please include those details, too.
Got questions or want to discuss something with our team? **[Join us on Slack](https://join.slack.com/t/venafi-integrations/shared_invite/zt-i8fwc379-kDJlmzU8OiIQOJFSwiA~dg)**!_
<!-- HEADER END-->

## What is the purpose of OpenSSH agent (`ssh-agent`)?
The OpenSSH authentication agent (ssh-agent) is a program that stores SSH keys used for authentication in a process memory, so users are not prompted for passphrase when using `ssh` or `scp` to connect to hosts.

### How to check if OpenSSH agent is running?
You can check if OpenSSH agent is running by executing the following command:

```bash
$ vssh openssh agent status
```

### How to start OpenSSH agent?

<details>
    <summary>Linux or macOS</summary>

#### Start OpenSSH agent
You can start OpenSSH agent by executing the following command:
```bash
$ eval `ssh-agent`
```
</details>

<details>
    <summary>Windows</summary>

#### Start OpenSSH agent
By default, the service of OpenSSH agent is disabled. You have to enable and start it by executing the following command:

```PowerShell
# Make sure you're running as an Administrator.
Get-Service ssh-agent | Set-Service -StartupType Manual

# Start the service
Start-Service ssh-agent

# This should return a status of Running
Get-Service ssh-agent
```

Once you verify that the service is running, you can use the command below to set the agent to start automatically on boot.
```PowerShell
# Make sure you're running as an Administrator.
Get-Service ssh-agent | Set-Service -StartupType Automatic
```
For detailed information on how to start OpenSSH agent on Windows, please refer to [this article](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement).
</details>