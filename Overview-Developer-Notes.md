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

## Instructions
* Check out the inethi git repository:
```bash
git clone https://github.com/iNethi/inethi.git
```
* List all the branches:
```bash
cd inethi
git branch -a
```
* Checkout the branch you want to work with. We choose **feature-ubuntu-26.04-support**.
```bash
git checkout feature-ubuntu-26.04-support
```
* Confirm you are now in the feature-ubuntu-26.04-support branch.
```bash
 git branch -a
* feature-ubuntu-26.04-support
  main
  remotes/origin/HEAD -> origin/main
  remotes/origin/feature-ubuntu-26.04-support
  remotes/origin/main
```
> [!TIP]
> * Always use the short branch name without remotes/origin/ when checking out.
> * Instead of checkout there is the newer switch command:
> ```bash
> git switch feature-ubuntu-26.04-support 
> ```
