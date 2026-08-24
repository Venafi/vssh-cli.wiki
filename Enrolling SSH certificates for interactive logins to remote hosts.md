<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# Enrolling SSH certificates for interactive logins to remote hosts

`vssh login` authenticates you to SSH Manager and loads a short-lived certificate into your OpenSSH agent. After that you `ssh` to a host as usual, and the agent presents the certificate. When it expires, access ends with no cleanup on the host.

For the full command reference, see [login](Command-login). For the start-to-finish setup including the server side, see [Interactive user access](Tutorial-Interactive-user-access).

## Before you start

- vSSH is installed and on your PATH. See [Installing or updating to the latest version](Installing-or-updating-to-the-latest-version).
- Your OpenSSH agent is running. See [OpenSSH authentication agent](OpenSSH-authentication-agent).
- You know the service URL and, if required, the template name.
- The target hosts trust the CA. See [SSH server administration](Guide-SSH-server-administration).

## Save your connection details

Store the URL in a profile so you do not repeat it:

```bash
vssh profile set url=https://tpp.example.com
```

See [Working with configuration profiles](Working-with-configuration-profiles).

## Log in

```bash
vssh login
```

vSSH authenticates, enrolls a certificate, and loads it into your agent. It prints the identity and time left:

```
Enrolled certificate for Users - Web Admins
  Principals: web-admins
  Valid for:  11h59m
```

To sign in through your identity provider with MFA, use browser SSO:

```bash
vssh login --auth browser
```

## Choose a template

If you are allowed to use more than one template, vSSH asks you to pick one. Name it directly to skip the prompt:

```bash
vssh login alice --template "Users - Web Admins"
```

## Set the session length

The default is 12 hours. Request less for a short task:

```bash
vssh login --session-time 2h
```

## Connect

```bash
ssh deploy@app01.example.com
```

Check what is loaded:

```bash
vssh status
```

## Hosts without an agent

On a host with no agent, write the credential to disk instead:

```bash
vssh login --add-keys-to disk --out-file ~/.ssh/id_ssh_manager --create-ssh-config
```

Then connect with `ssh -i ~/.ssh/id_ssh_manager` or the generated config.

## End the session

The certificate expires on its own. To clear it early:

```bash
vssh logout
```

## Related pages

- [login](Command-login)
- [logout](Command-logout)
- [status](Command-status)
- [Interactive user access](Tutorial-Interactive-user-access)
