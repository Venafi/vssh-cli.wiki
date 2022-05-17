<!-- HEADER BEGIN-->
<img src="https://raw.githubusercontent.com/Venafi/vssh-cli/master/.github/images/Venafi_LOGO_OrangeWhite_rgb_f.svg#gh-dark-mode-only" width="200px">

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)  
_To report a problem or share an idea, use **[Issues](../issues)**; and if you have a suggestion for fixing the issue, please include those details, too.
Got questions or want to discuss something with our team? **[Join us on Slack](https://join.slack.com/t/venafi-integrations/shared_invite/zt-i8fwc379-kDJlmzU8OiIQOJFSwiA~dg)**!_
<!-- HEADER END-->

# Installing or updating the latest version of the vSSH CLI

This topic describes how to install or update the latest release of the vSSH CLI on supported operating systems. For information on the latest releases of vSSH CLI, see the [vSSH CLI releases](../../../releases/latest).

## Install the vSSH CLI
<details>
    <summary>Installation on Linux</summary>
    
### Installation requirements
- You must be able to extract or "unzip" the downloaded package. If your operating system doesn't have the built-in unzip command, use an equivalent.
- vSSH CLI is supported on 32- and 64-bit versions of recent distributions of CentOS, Fedora, and Ubuntu.

### Install the vSSH CLI
Follow these steps from the command line to install the vSSH CLI on Linux.

```bash
$ curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o "vssh.zip"
unzip vssh.zip
./vssh version
```
1. Download the vSSH CLI archive in one of the following ways:
- Use the `curl` command – The `-o` option specifies the file name that the downloaded package is written to. The options on the following example command write the downloaded file to the current directory with the local name `vssh.zip`.
```bash
$ curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o "vssh.zip"
```
- Downloading from the URL – To download the vSSH CLI archive with your browser, go to [vSSH CLI releases](../../../releases/latest).
2. Unzip the archive. If your Linux distribution doesn't have a built-in unzip command, use an equivalent to unzip it. The following command unzips the package and creates a file named `vssh` under the current directory.
```bash
$ unzip vssh.zip
```
3. Confirm the installation with the following command.
```bash
$ ./vssh version
  Venafi SSH CLI Utility                 
  Version: 1.0.2022                     
  Build Time: 2022.065000
```
</details>

<details>
    <summary>Installation on macOS</summary>
    
### Installation requirements
- vSSH CLI is supported on Mac with Intel chip (most common) and Apple chip (Nov 2020 and later).

### Install the vSSH CLI
Follow these steps from the command line to install the vSSH CLI on macOS.

```bash
$ curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_darwin_amd64.zip" -o "vssh.zip"
unzip vssh.zip
./vssh version
```
1. Download the vSSH CLI archive in one of the following ways:
- Use the `curl` command – The `-o` option specifies the file name that the downloaded package is written to. The options on the following example command write the downloaded file to the current directory with the local name `vssh.zip`.
```bash
$ curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_darwin_amd64.zip" -o "vssh.zip"
```
- Downloading from the URL – To download the vSSH CLI archive with your browser, go to [vSSH CLI releases](../../../releases/latest).
2. Unzip the archive. The following example command unzips the package and creates a file named `vssh` under the current directory.
```bash
$ unzip vssh.zip
```
3. Confirm the installation with the following command.
```bash
$ ./vssh version
Venafi SSH CLI Utility                 
Version: 1.0.2022                     
Build Time: 2022.065000
```
</details>

<details>
    <summary>Installation on Windows</summary>
    
### Installation requirements
- vSSH CLI is supported on Microsoft-supported versions of Windows.

### Install the vSSH CLI
Follow these steps to install the vSSH CLI on Windows.

1. Go to [vSSH CLI releases](../../../releases/latest) to download the vSSH CLI utility for your version of Windows.
2. Unzip the archive. If your macOS doesn't have a built-in unzip command, use an equivalent to unzip it. The following example command unzips the package and creates a file named `vssh` under the current directory.
```bash
$ unzip vssh.zip
```
3. Confirm the installation with the following command.
```bash
$ .\vssh.exe version
  Venafi SSH CLI Utility                 
  Version: 1.0.2022                     
  Build Time: 2022.065000
```
</details>

## Update the vSSH CLI
If you are updating to the latest version, use the steps below on any supported operating system.

```bash
$ vssh update
  Looking for updates from Venafi/vssh-cli...  
  ? New version 1.0.2022 is available. Do you want to update (from 1.0.2021)? Yes
  Successfully updated to version 1.0.2022
```
If the `vssh` command cannot be found, you may need to restart your terminal or follow the instructions in [Adding vSSH CLI to your OS path](Adding_the_vSSH_CLI_to_your_path.md).

# Next steps
After completing the steps in [Prerequisites to use vSSH CLI with Venafi SSH Protect](Prerequisites_to_use_vSSH_CLI_with_Venafi_SSH_Protect.md) and installing the vSSH CLI, you should perform a [quick setup](Working_with_configuration_profiles.md#quick-configuration) to configure the vSSH CLI.