- Every operating system has a shell and to  interact with it, we must use a `terminal emulator`. Here are some of the most common terminal emulators:

| **Terminal Emulator**                                          | **Operating System**     |
| :------------------------------------------------------------- | :----------------------- |
| [Windows Terminal](https://github.com/microsoft/terminal)      | Windows                  |
| [cmder](https://cmder.app)                                     | Windows                  |
| [PuTTY](https://www.putty.org)                                 | Windows                  |
| [kitty](https://sw.kovidgoyal.net/kitty/)                      | Windows, Linux and MacOS |
| [Alacritty](https://github.com/alacritty/alacritty)            | Windows, Linux and MacOS |
| [xterm](https://invisible-island.net/xterm/)                   | Linux                    |
| [GNOME Terminal](https://en.wikipedia.org/wiki/GNOME_Terminal) | Linux                    |
| [MATE Terminal](https://github.com/mate-desktop/mate-terminal) | Linux                    |
| [Konsole](https://konsole.kde.org)                             | Linux                    |
| [Terminal](https://en.wikipedia.org/wiki/Terminal_\(macOS\))   | MacOS                    |
| [iTerm2](https://iterm2.com)                                   | MacOS                    |
### Command Language Interpreters

- A `command language interpreter` is a program working to interpret the instructions provided by the user and issue the tasks to the operating system for processing.
- Many different command language interpreters can be used, some of which are also called `shell scripting languages` or `Command and Scripting interpreters` as defined in the [Execution techniques](https://attack.mitre.org/techniques/T1059/) of the `MITRE ATT&CK Matrix`.
### Hands-on with Terminal Emulators and Shells
- This $ sign is used in Bash, Ksh, POSIX, and many other shell languages to mark the start of the `shell prompt` where the user can begin typing commands and other input. It is an indication of the command language interpreter in use.

### Shell Validation from 'ps'

- Another way to identify the command line interpreter in use is typing `ps` and hitting enter.

```shell-session
Kage2519@htb[/htb]$ ps

    PID TTY          TIME CMD
   4232 pts/1    00:00:00 bash
  11435 pts/1    00:00:00 ps
```

Here we can see that bash is the it is using Bash command line interpreter.

### Shell Validation Using 'env'

- We can also find out what shell language is in use by viewing the environment variables using the `env` command:

```shell-session
Kage2519@htb[/htb]$ env

SHELL=/bin/bash
```

**Note**:- `$PSversiontable` variable can be used in Powershell to gain details about the powershell   PS [10.10.15.146] /home/htb-ac-1330155 > $PSversiontable

Name                           Value
----                           -----
PSVersion                      7.5.3
PSEdition                      Core
GitCommitId                    7.5.3
OS                             Parrot Security 6.4 (lorikeet)
Platform                       Unix
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0…}
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1
WSManStackVersion              3.0
