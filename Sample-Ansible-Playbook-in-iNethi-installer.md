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
* They are primarily Docker containers.
* Along with the iNethi installation is a Traefik Docker container that serves as the main contact point for network traffic.
* Other Docker containers include rules that are used by the Traefik container to determine the routing of network traffic.
* In this page we will introduce a simple **Hello iNethi** Docker container which runs Nginx and will be living under https://hello.inethilocal.net.

## Add a new Ansibile installable item.
* Edit **main.py** and look for the **SERVICES** variable then add a new item to the list.
```python
# Available services
SERVICES = {
    'azuracast': 'Azuracast - Self-hosted web radio management',
    'dnsmasq': 'DNSMasq - DNS server',
    'jellyfin': 'Jellyfin - Media server',
    'keycloak': 'Keycloak - Identity and access management',
    'kiwix': 'Kiwix - Offline Wikipedia reader',
    'moodle': 'Moodle - Learning management system',
    'nextcloud': 'Nextcloud - File sharing, backups and collaboration',
    'radiusdesk': 'RADIUSdesk - Network management',
    'splash': 'Splash - Captive portal',
    'wordpress': 'WordPress - build your own website',
    'open5gs' : 'Open5GS - building and managing your own NR/LTE mobile network',
    'open5gs_nms' : 'NMS for Open5GS',
    'hello_inethi' : 'Hello iNethi sample app' #Add our sample app
}
```
* Next we will look at the convention of the Ansibile playbook in terms of files and folders

## Ansible playbooks folder structure
*  Under the inethi folder is an ``ansibile`` folder where all the playbooks reside.
* You need to add a .yml file which name should match the key in the Python dictionary.
* In our case the file will be called ``hello_inethi.yml``.
* The structure of the playbook follows a common pattern where it in turn calls a matching folder under the ``ansible/roles`` folder.
* In our case the folder will be (complete path) ``inethi/ansible/roles/hello_inethi``.

```yaml
---
- name: Set up Hello iNethi
  hosts: localserver
  become: true
  vars_files:
    - vault/production.yml
  roles:
    - hello_inethi
```

## Ansible Roles
* An Ansible playbook can call more than one role although with the iNethi installer it is typically just one.
* A role will contain a ``tasks`` and optional ``files`` folder.

### Tasks
* The tasks folder will have a **main.yml** file which in turn might call other tasks.
* Lets look how our **Hello iNethi** playbook tasks look like.
* Contents of ```main.yml```.
```yaml
---
- name: Create folders for Hello iNethi
  import_tasks: folders.yml
- name: Copy files to server
  import_tasks: files.yml
- name: Create Hello iNethi docker container
  import_tasks: docker.yml
```
* The main task in turn calls three sub tasks
  * **folders.yml** - Creates the required folders.
  * **files.yml** - Copy some example files the directory where Nginx will serve the content from.
  * **docker.yml** - Install and set the Nginx docker container up.
* Contents of ```folders.yml```.
```yaml
---
- name: Create Hello iNethi directory
  file:
    path: "{{ item }}"
    state: directory
    mode: '0745'
  with_items:
    - "{{ DATA_MOUNT }}/hello_inethi"
    - "{{ DATA_MOUNT }}/hello_inethi/html"
```
* Contents of ```files.yml```.
```yaml
---
- name: Copy files to Server
  copy:
    src: files/
    dest: "{{ DATA_MOUNT }}/hello_inethi"

- name: Copy Hello iNethi files to Nginx
  copy:
    src: "{{ DATA_MOUNT }}/hello_inethi/generic-hello_inethi"
    dest: "{{ DATA_MOUNT }}/hello_inethi/html/"
    remote_src: yes

- name: Set permissions on Nginx volume
  file:
    path: "{{ DATA_MOUNT }}/hello_inethi"
    mode: '0745'
    recurse: yes

```
* Contents of ```docker.yml```.
```yaml
- name: Start Hello iNethi Docker Container
  docker_container:
    name: inethi-hello
    image: nginx:latest
    restart_policy: unless-stopped
    state: started
    volumes:
      - "{{ DATA_MOUNT }}/hello_inethi/html/generic-hello_inethi:/usr/share/nginx/html"
    labels:
      traefik.enable: "true"
      traefik.http.routers.hello_inethi.rule: "Host(`hello.{{ INETHI_LOCAL_DOMAIN }}`)"
      traefik.http.routers.hello_inethi.entrypoints: "websecure"
    networks:
      - name: "{{ BRIDGE }}"
```
### files
* Under the ``files`` folder we have a sub folder called ``generic-hello_inethi``.
* This folder contains a simple ``index.html`` file.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello iNethi Docker</title>
</head>
<body>

    <h1>Hello iNethi Docker!</h1>
    <p>Welcome to my first iNethi Docker</p>

</body>
</html>

```
### Folders recap
* **roles** -> ``inethi/ansible/roles/hello_inethi``
  * **tasks** - ``inethi/ansible/roles/hello_inethi/tasks`` - Start with ``main.yml`` which calls other tasks
  * **files** - ``inethi/ansible/roles/hello_inethi/files`` - Optional and can be used by the tasks.