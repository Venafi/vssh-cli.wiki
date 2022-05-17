<!-- HEADER BEGIN-->
<img src="https://raw.githubusercontent.com/Venafi/vssh-cli/master/.github/images/Venafi_LOGO_OrangeWhite_rgb_f.svg#gh-dark-mode-only" width="200px">

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)  
_To report a problem or share an idea, use **[Issues](../issues)**; and if you have a suggestion for fixing the issue, please include those details, too.
Got questions or want to discuss something with our team? **[Join us on Slack](https://join.slack.com/t/venafi-integrations/shared_invite/zt-i8fwc379-kDJlmzU8OiIQOJFSwiA~dg)**!_
<!-- HEADER END-->

# Adding the vSSH CLI to your path
After downloading the vSSH CLI, you can add it to the operating system's `PATH` environment variable. 

To add the vSSH CLI to your PATH, use the following instructions appropriate for your operating system.

## Linux and macOS
1. Find your shell's profile script in your user directory. If you're not sure which shell you have, run `echo $SHELL`.

```bash
$ ls -a ~
.  ..  .bash_logout  .bash_profile  .bashrc  Desktop  Documents  Downloads
```
- Bash – `.bash_profile`, `.profile`, or `.bash_login`
- Zsh – `.zshrc`
- Tcsh – `.tcshrc`, `.cshrc`, or `.login`

2. Add an export command to your profile script. The following command adds your local bin to the current `PATH` variable.
```bash
export PATH=/usr/local/bin:$PATH
```
3. Reload the updated profile into your current session.
```bash
$ source ~/.bash_profile
```

## Windows
1. In a Windows Command Prompt, use the `where` command with the `/R path` parameter to find the `vssh` file location. The results return all folders containing `vssh`.
```bash
c:\> where /R c:\ vssh.exe
    c:\Program Files\Venafi\vssh\vssh.exe
```
2. Press the Windows key and enter environment variables.
3. From the list of suggestions, choose Edit environment variables for your account.
4. Choose PATH, and then choose Edit.
5. Add the path you found in the first step into the Variable value field, for example, c:\Program Files\Venafi\vssh\vssh.exe
6. Choose OK twice to apply the new settings.
7. Close any running command prompts and reopen the command prompt window.
