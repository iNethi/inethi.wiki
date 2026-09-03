# Overview Developer Notes
## Introduction
* The iNethi Platform consists of various components.
* There are a few key components required for everything to work as intended
* The recommended way to install these components is to check-out the inethi Git repo and run the installer scripts from the inethi repo.
## Requirements
* A machine running Ubuntu 26.04 with ssh and Internet access.
* Enable **passwordless sudo** for the shell user.
```bash
sudo visudo
# At the bottom of this file, add the line (if the username is 'system')
system ALL=(ALL) NOPASSWD: ALL
```
