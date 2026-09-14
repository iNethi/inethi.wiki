# Sample Ansible Playbook in iNethi installer
## Background
* The inethi installer is run with the following commands:
```bash
git clone https://github.com/iNethi/inethi.git
cd inethi
./pre-installation.sh
source venv/bin/activate
python3 main.py
```
* The main.py script presents a list of items that can be installed.
* They are primarily Docker containers
* Along with the iNethi installation is a Traefik Docker container that serves as the main contact point for network traffic.
* Other Docker containers include rules that are used by the Traefik container to determine the routing of network traffic.
* In this page we will introduce a simple **Hello iNethi** Docker container which runs Nginx and will be living under https://hello.inethilocal.net.
