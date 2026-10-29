<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Compatible with TPP 23.1+](https://img.shields.io/badge/Compatibility-TPP%2023.1+-f9a90c)
<!-- HEADER END -->

# Installing or updating the latest version of the vSSH CLI

This topic describes how to install or update the latest release of the vSSH CLI on supported operating systems. For information on the latest releases of vSSH CLI, see the [vSSH CLI releases](../releases/latest).

## Quick installation
To quickly install vSSH CLI on Linux or macOS, download the archive for your platform, unzip it, and move the `vssh` binary onto your `PATH`. The examples below install to `/usr/local/bin/` and may require `sudo`.

Linux (x64)
```bash
curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o vssh.zip && unzip -o vssh.zip && sudo install -m 0755 vssh /usr/local/bin/vssh
```

macOS (Apple silicon)
```bash
curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_darwin_arm64.zip" -o vssh.zip && unzip -o vssh.zip && sudo install -m 0755 vssh /usr/local/bin/vssh
```

macOS (Intel)
```bash
curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_darwin_amd64.zip" -o vssh.zip && unzip -o vssh.zip && sudo install -m 0755 vssh /usr/local/bin/vssh
```

Windows (x64) — run in PowerShell. The example installs to `%USERPROFILE%\bin`; add that folder to your `PATH` as described in [Adding vSSH CLI to your OS path](Adding-the-vSSH-CLI-to-your-path).
```PowerShell
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
$ProgressPreference = 'SilentlyContinue'
New-Item -ItemType Directory -Force "$env:USERPROFILE\bin" | Out-Null
Invoke-WebRequest "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_windows_amd64.zip" -OutFile "$env:TEMP\vssh.zip" -UseBasicParsing
Expand-Archive "$env:TEMP\vssh.zip" -DestinationPath "$env:USERPROFILE\bin" -Force
Remove-Item "$env:TEMP\vssh.zip"
```

You can also download the [Windows x64 (zip)](../releases/latest/download/vssh_windows_amd64.zip) archive and extract it yourself.

## Step-by-step manual installation
<details>
    <summary>Installation on Linux</summary>
    
### Installation requirements
- You must be able to extract or "unzip" the downloaded package. If your operating system doesn't have the built-in unzip command, use an equivalent.
- vSSH CLI is supported on 32- and 64-bit versions of recent distributions of CentOS, Fedora, and Ubuntu.

### Install the vSSH CLI
Follow these steps from the command line to install the vSSH CLI on Linux.

```bash
$ curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o "vssh.zip"
$ unzip vssh.zip
$ ./vssh version
```
1. Download the vSSH CLI archive in one of the following ways:
- Use the `curl` command: The `-o` option specifies the file name that the downloaded package is written to. The options on the following example command write the downloaded file to the current directory with the local name `vssh.zip`.
```bash
$ curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o "vssh.zip"
```
- Downloading from the URL: To download the vSSH CLI archive with your browser, go to [vSSH CLI releases](../releases/latest).
2. Unzip the archive. If your Linux distribution doesn't have a built-in unzip command, use an equivalent to unzip it. The following command unzips the package and creates a file named `vssh` under the current directory.
```bash
$ unzip vssh.zip
```
3. Confirm the installation with the following command.
```bash
$ ./vssh version
  Palo Alto Networks SSH CLI Utility v1.0.2026
  Build Time: 20 Feb 26 11:13 UTC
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
$ unzip vssh.zip
$ ./vssh version
```
1. Download the vSSH CLI archive in one of the following ways:
- Use the `curl` command: The `-o` option specifies the file name that the downloaded package is written to. The options on the following example command write the downloaded file to the current directory with the local name `vssh.zip`.
```bash
$ curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_darwin_amd64.zip" -o "vssh.zip"
```
- Downloading from the URL: To download the vSSH CLI archive with your browser, go to [vSSH CLI releases](../releases/latest).
2. Unzip the archive. The following example command unzips the package and creates a file named `vssh` under the current directory.
```bash
$ unzip vssh.zip
```
3. Confirm the installation with the following command.
```bash
$ ./vssh version
  Palo Alto Networks SSH CLI Utility v1.0.2026
  Build Time: 20 Feb 26 11:13 UTC
```
</details>

<details>
    <summary>Installation on Windows</summary>
    
### Installation requirements
- vSSH CLI is supported on Microsoft-supported versions of Windows.

### Install the vSSH CLI
Follow these steps to install the vSSH CLI on Windows.

1. Download the vSSH CLI archive in one of the following ways:
- Use the `Invoke-WebRequest` command: The `-OutFile` option specifies the file name that the downloaded package is written to. The following example command writes the downloaded file to the current directory with the local name `vssh.zip`.
```PowerShell
PS C:\> Invoke-WebRequest "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_windows_amd64.zip" -OutFile vssh.zip -UseBasicParsing
```
- Downloading from the URL: To download the vSSH CLI archive with your browser, go to [vSSH CLI releases](../releases/latest).
2. Unzip the archive. The following PowerShell command unzips the package and creates a file named `vssh` under the current directory.
```PowerShell
PS C:\> Expand-Archive vssh.zip -DestinationPath .
```
3. Confirm the installation with the following command.
```PowerShell
PS C:\> .\vssh.exe version
  Palo Alto Networks SSH CLI Utility v1.0.2026
  Build Time: 20 Feb 26 11:13 UTC
```
</details>

## Update the vSSH CLI
If you are updating to the latest version, use the steps below on any supported operating system.

```bash
$ vssh update
  Looking for vSSH updates from Venafi/vssh-cli...
  ? New version 1.0.2026 is available. Do you want to update (from 1.0.2025)? Yes
  Successfully updated to version 1.0.2026
```
If the `vssh` command cannot be found, you may need to restart your terminal or follow the instructions in [Adding vSSH CLI to your OS path](Adding-the-vSSH-CLI-to-your-path).

`vssh update` accepts flags to control the source of the update, including `--owner-repo`, `--pat` (a GitHub personal access token for a private repository), and `--pre-release`. See [update](Command-update).

# Next steps
After completing the steps in [Prerequisites to use vSSH CLI with Venafi SSH Protect](Prerequisites-to-use-vSSH-CLI-with-Venafi-SSH-Protect) and installing the vSSH CLI, you should perform a [quick setup](Working-with-configuration-profiles#quick-configuration) to configure the vSSH CLI.