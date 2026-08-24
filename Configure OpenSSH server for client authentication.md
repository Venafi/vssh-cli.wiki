<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

## Configure OpenSSH server on your hosts to allow client authentication

This document describes how to configure OpenSSH server to allow client authentication using SSH client certificates by trusting the SSH certificate authority (CA). vSSH CLI requests SSH certificates from Palo Alto Networks SSH Manager.

> **Note:** On Linux you can do the whole configuration in one command with [`vssh openssh server configure`](Command-openssh). The manual steps below apply to any platform and show what that command automates. For the broader picture, see [SSH server administration](Guide-SSH-server-administration).

### Prerequisites
To perform the tasks described in this document, you'll need:
- Access to SSH Manager version 21.4 or later.
- vSSH CLI utility. You can download it from [here](../../../releases/latest)
- Completed the [prerequisites to use vSSH CLI with SSH Manager](Prerequisites-to-use-vSSH-CLI-with-Venafi-SSH-Protect) document.


### OpenSSH server configuration
We are going to configure a Linux host to trust the SSH CA of SSH Manager.

1. Open terminal and connect to the Linux host that you want to configure.
2. Make sure that you have the vSSH CLI installed. If you don't have it, you can follow [the instructions](Installing-or-updating-to-the-latest-version) to install it.
3. Retrieve the public key of your SSH CA and store it to a file (e.g., `/etc/ssh/trusted_user_ca_keys`). Use `vssh service ca retrieve` command.
```bash
user@linux:~$ vssh service ca retrieve
  Logging in as alice...              
? Enter password for user alice: [? for help] ************
  Authenticating...                            
? Select the templates that you want to use: Users - Web Admins
? How are you going to use the retrieved CA keys: I will use them to configure OpenSSH server to allow client access
? Do you want to save the CA keys to the file system? Yes, save them to a file
? Enter file name: /etc/ssh/trusted_user_ca_keys
  Saving CA public keys to /etc/ssh/trusted_user_ca_key
```
> **Note:**
> To automate the process of retrieving the CA public key, you can use `vssh` in noninteractive mode. Just pass all the necessary information using flags. 
</br>Example: `vssh service ca retrieve --no-prompt --template "Users - Web Admins" --use-to-configure openssh_server --out-file trusted_user_ca_keys.pub`

4. Open `/etc/ssh/sshd_config` and add the following lines to the end of the file. 
```
TrustedUserCAKeys /etc/ssh/trusted_user_ca_keys
```
- **TrustUserCAKeys**: The public key of the SSH certificate authority used to verify SSH client certificates.
5. Test the OpenSSH server configuration by running the following command:
```bash
user@linux:~$ /usr/local/sbin/sshd -t -f /etc/ssh/sshd_config
user@linux:~$ echo $?
0
```
- **/usr/local/sbin/sshd**: The path to the OpenSSH server. You may need to change it if OpenSSH server is installed on a different location.
6. Restart OpenSSH server.
```bash
user@linux:~$ sudo systemctl restart sshd
```
### Test the configuration
You can test the configuration by connecting to the Linux host from another host (e.g., your workstation).

1. Enroll an SSH certificate for interactive logins using `vssh login` command.
```bash
user@workstation:~$ vssh login
  Logging in as alice...              
? Enter password for user alice: [? for help] ************
  Authenticating...
  Logged in as alice                            
  One template (Users - Web Admins) found. Using it.    
  Your identity is alice            
  Your role is Users - Web Admins (expires in 12 hours) 
  Credentials have been added to your OpenSSH agent. 
  Now you can perform SSH logins to remote servers.
```

2. Open an interactive SSH session to a remote host.
```bash
user@workstation:~$ ssh alice@web.example.com
Linux web.example.com 5.10.0-10-amd64

You have new mail.
Last login: Tue May 17 13:20:12 2022 from 172.17.254.151

alice@web:~$ 
```