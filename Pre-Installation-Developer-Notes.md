# Pre Installation Developer Notes
## Introduction
* To install a iNethi system it is recommended that you use Ubuntu 26.04.
* The instructions include the following steps:
   * Checking the inethi repository out.
   * Run the **pre-installation.sh** script under the **inethi** folder of the checked out repository.
* The iNethi installer makes use of the Ansibile software to install the various components which the system consist of.
* The **pre-installation.sh** script sets everything up for the Ansibile installer to work correct.
* If you are familiar with Linux you will see that the  **pre-installation.sh** script does a lot of the standard Linux items.
* We will list them here and we will also cover the items that might be new to the average Linux user in more detail in order to give you a better understanding of the system.
## The basics
* Run system updates using the apt command.
* Install python3.
* Install pip3 which is the package manager for Python.
* Install Ansibile which we will use later to install the iNethi system.
* Install OpenSSH server.
* This brings us to the end of the basics section. 
* Next we will cover some items that might be new to the average Linux user 

## In more detail
### sshpass
* The script installs **sshpass**.
* **sshpass** is a lightweight, command-line utility designed to automate SSH password authentication for non-interactive sessions.
* Because standard SSH forces direct keyboard interaction to prevent automation scripts from exposing passwords, sshpass solves this by running SSH inside a dedicated pseudo-terminal (TTY), tricking it into believing a human is manually typing the password.

### python3-venv
* The script installs **python3-venv**.
* **python3-venv** installs Python's built-in **venv** module for creating isolated virtual environment.
* It helps with the following:
   * **Isolation:** Keeps project packages separate from your global system Python and other projects.
   * **Version Control:** Prevents dependency conflicts when different projects require different versions of the same library.
   * **Cleanliness:** Avoids cluttering your main operating system environment with project-specific tools.
* The script does the following with the virtual environment:
   * Creates a Python virtual environment in venv/ directory
   * Installs Python dependencies from **requirements.txt**.
   * The dependencies are primarily Ansible related Python modules which the Ansibile installer scripts will use. (Using Python to use Ansibile).

### ansible-galaxy
* **Ansibile-galaxy** is already installed as part of Ansible.
* **Ansible Galaxy** is a command-line tool and online hub used to find, share, and download pre-packaged automation content for Ansible.
* Installs Ansible collections from requirements.yml.
* It actually only installs one item: **community.docker**.

### Configuration Files
* Copies .env.example → .env (if not exists)
* Copies default_passwords.json.example → default_passwords.json (if not exists)

This brings us to the end of the Pre-Installation routine.

 

