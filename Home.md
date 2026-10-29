<!-- HEADER BEGIN -->
<img alt="Palo Alto Networks" src="https://raw.githubusercontent.com/wiki/Venafi/vssh-cli/images/panw-logo-light-bg.svg" width="220">

**SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Compatible with TPP 23.1+](https://img.shields.io/badge/Compatibility-TPP%2023.1+-f9a90c)
<!-- HEADER END -->

# vSSH CLI

vSSH CLI is a command line tool that requests SSH certificates from Palo Alto Networks SSH Manager and puts them to work. It authenticates to the service, gets a short-lived SSH certificate from an issuance template, and loads it into your OpenSSH agent or writes it to disk. It also configures OpenSSH servers to trust the SSH certificate authority (CA), retrieves CA public keys, and manages access tokens.

The tool replaces long-lived SSH keys with certificates that expire on their own. There is no key to rotate manually and no authorized_keys file to maintain per host. A server trusts the CA once, and every valid certificate the CA issues is accepted until it expires.

## Who this is for

| You are on a... | Start here |
| --- | --- |
| **Security team** | [Securing SSH access with certificates](Guide-Securing-SSH-access) |
| **DevOps / platform team** | [CI/CD automation](Guide-CI-CD-automation) |
| **Team that runs SSH servers** | [SSH server administration](Guide-SSH-server-administration) |
| **New to the tool** | [Interactive user access tutorial](Tutorial-Interactive-user-access) |

## How it works

1. You authenticate to SSH Manager (password, browser SSO, an access token, or a JWT from a CI system).
2. vSSH requests a certificate from an issuance template that defines the policy (principals, validity, allowed source addresses, and so on).
3. vSSH loads the private key and certificate into your OpenSSH agent, or writes them to disk for an application or host.
4. You connect with `ssh`. The server accepts the certificate because it trusts the CA that signed it.

## Compatibility

vSSH CLI is tested against the latest release of Palo Alto Networks SSH Manager. General functionality works with SSH Manager (TPP) 23.1 or higher.

## Quick installation

Linux (x64) — download, unzip, and move onto your `PATH` (may require sudo):

```bash
curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_linux_amd64.zip" -o vssh.zip && unzip -o vssh.zip && sudo install -m 0755 vssh /usr/local/bin/vssh
```

macOS (Apple silicon):

```bash
curl -L "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_darwin_arm64.zip" -o vssh.zip && unzip -o vssh.zip && sudo install -m 0755 vssh /usr/local/bin/vssh
```

Windows (x64) — run in PowerShell, then add `%USERPROFILE%\bin` to your `PATH` (see [Adding the vSSH CLI to your path](Adding-the-vSSH-CLI-to-your-path)):

```PowerShell
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
$ProgressPreference = 'SilentlyContinue'
New-Item -ItemType Directory -Force "$env:USERPROFILE\bin" | Out-Null
Invoke-WebRequest "https://github.com/Venafi/vssh-cli/releases/latest/download/vssh_windows_amd64.zip" -OutFile "$env:TEMP\vssh.zip" -UseBasicParsing
Expand-Archive "$env:TEMP\vssh.zip" -DestinationPath "$env:USERPROFILE\bin" -Force
Remove-Item "$env:TEMP\vssh.zip"
```

Or download the [Windows x64 (zip)](../releases/latest/download/vssh_windows_amd64.zip) archive and extract it yourself.

Full instructions are in [Installing or updating to the latest version](Installing-or-updating-to-the-latest-version).

## Quick start: interactive login

Configure a profile once, then log in and connect.

```bash
$ vssh profile configure --url https://tpp.example.com --user alice --template-login "Users - Web Admins"
? Profile name: default
? Service URL: https://tpp.example.com
? Username for authentication: alice
? [Login Operation] Template name: Users - Web Admins
? [Enroll Operation] Template name:
? Do you want to configure more settings? No
? Do you want to save the configuration (as 'default')? Yes
  Configuration profile 'default' was successfully saved.
```

```bash
$ vssh login
  Logging in as alice...
? Enter password for user alice: ************
  Authenticating...
  Logged in as alice
  One template (Users - Web Admins) found. Using it.
  Your identity is alice
  Your role is Users - Web Admins (expires in 12 hours)
  Credentials have been added to your OpenSSH agent.
  Now you can perform SSH logins to remote servers.
```

```bash
$ ssh alice@web.example.com
alice@web:~$
```

Before this works, an administrator completes the [prerequisites](Prerequisites-to-use-vSSH-CLI-with-Venafi-SSH-Protect) and the target host trusts the CA. See [SSH server administration](Guide-SSH-server-administration).

## Documentation

**Getting started**
- [Installing or updating to the latest version](Installing-or-updating-to-the-latest-version)
- [Adding vSSH CLI to your PATH](Adding-the-vSSH-CLI-to-your-path)
- [Prerequisites](Prerequisites-to-use-vSSH-CLI-with-Venafi-SSH-Protect)

**Configuration**
- [Working with configuration profiles](Working-with-configuration-profiles)
- [Command line options](Command-line-options)
- [OpenSSH authentication agent](OpenSSH-authentication-agent)
- [Configure OpenSSH server for client authentication](Configure-OpenSSH-server-for-client-authentication)

**Authentication**
- [Authentication methods](Authentication-methods)

**Guides**
- [Securing SSH access with certificates](Guide-Securing-SSH-access)
- [CI/CD automation](Guide-CI-CD-automation)
- [SSH server administration](Guide-SSH-server-administration)

**Tutorials (end to end)**
- [Interactive user access](Tutorial-Interactive-user-access)
- [Machine identity for apps and hosts](Tutorial-Machine-identity-for-apps-and-hosts)
- [CI/CD pipeline enrollment](Tutorial-CI-CD-pipeline-enrollment)

**Task tutorials**
- [Interactive logins to remote hosts](Enrolling-SSH-certificates-for-interactive-logins-to-remote-hosts)
- [Enroll a certificate for an application or host](Enrolling-an-SSH-certificate-for-an-application-or-host)
- [Renew a certificate](Renewing-an-SSH-certificate)
- [Retrieve the public keys of your SSH CAs](Retrieving-the-public-keys-of-your-SSH-CAs)

**Command reference**
- [Overview and global options](Command-reference)
- [login](Command-login), [logout](Command-logout), [certificate](Command-certificate), [profile](Command-profile), [service](Command-service), [openssh](Command-openssh), [status](Command-status), [update](Command-update), [version](Command-version)
- [Understanding return codes](Understanding-return-codes-from-the-vSSH-CLI)

## License

Copyright &copy; Palo Alto Networks, Inc. All rights reserved.

vSSH CLI is licensed under the Apache License, Version 2.0. See `LICENSE` for the full license text.
