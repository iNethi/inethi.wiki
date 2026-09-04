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

### Pre Installation
* The first script that you need to run is the **pre-installation.sh** script.
* This script prepares the environment for the main script which is called **main.py**.
* The script is **idempotent** which means you can run it multiple times without breaking things.

> [!NOTE]
> An operation is **idempotent** if you can run it multiple times and the result is always the same as running it once. The system ends up in the same final state regardless of how many times you apply the operation.

* After the **pre-installation.sh** completed you will be instructed to do the following:
   * Run: source venv/bin/activate
   * Run: python3 main.py

### Setting the environment 
* The first command is important since it puts you in an isolated Python environment which was prepared for you by the **pre-installation.sh** script.
* This is a powerful feature of Python that allows you to host multiple virtual environments, each with their own specific set of packages and versions of those packages.
* The one we will use includes the Ansible Python packages which are used by the main Python script.
```bash
source venv/bin/activate
#The result will give an indication that you are now in the specific virtual environment 
# Your prompt will be prefixed with the environment name in braces
(venv) system@inethi-dev:~/inethi$ 