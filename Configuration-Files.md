# Configuration files overview
* The iNethi installer includes a couple of default config files.
* This page will look at the config files used by the installer and how they fit together.
* The following is a list of those files which we will unpack here. 

| File | Description |
| --- | --- |
| .env.example → .env | Main configuration template |
| default_passwords.json.example → default_passwords.json | Service password templates |
| ansible/group_vars/all.yml  | Centralized Ansible variables |
| ansible/vault/production.yml  | Encrypted sensitive data (created during setup)  |

# .env
* Lets looks at the sample .env file provided:
```bash
# iNethi Environment Configuration
# Copy this file to .env and customize the values for your environment

# Environment Configuration
ENVIRONMENT=production
# Note: Only production environment is supported in this public repository

# Server Configuration
DEFAULT_SERVER_IP=192.168.1.100
DEFAULT_SERVER_USER=ubuntu
DEFAULT_AUTH_METHOD=password
# Options: password, key
DEFAULT_AUTH_VALUE=password_or_key_path
# Set this to your server password or SSH key path

# Ansible Configuration
ANSIBLE_VAULT_PASSWORD_FILE=.vault_password
ANSIBLE_CONFIG=ansible/ansible.cfg

# Logging Configuration
LOG_LEVEL=INFO
# Options: DEBUG, INFO, WARNING, ERROR

# Production Settings
ENABLE_DEBUG_MODE=false
SKIP_SSL_VERIFICATION=false

# Data Storage
DATA_MOUNT=/mnt/data

# Domain Configuration
INETHI_LOCAL_DOMAIN=inethilocal.net

# Docker Configuration
BRIDGE=inethi-bridge-traefik
DOCKER_BRIDGE=inethi-bridge-traefik
# Timezone
TIMEZONE=Africa/Johannesburg

# User/Group Configuration
PUID=1000
PGID=1000

# Service Selection (comma-separated list)
DEFAULT_SERVICES=traefik,nextcloud,jellyfin

# Monitoring Configuration
ENABLE_MONITORING=true
ENABLE_LOGGING=true

# Security Configuration
ENABLE_FIREWALL=true
ENABLE_SSL_STRICT=true
```

* This file defines some variables which are used by the installer.
> [!IMPORTANT]  
> It seems very little of these variables are used by the installer and duplicates are defined in ```ansible/group_vars/all.yml``` which are the actual ones used by the installer.

## Variables you might need to change in .env
* This file only have one variable that will need to be changed on a public server deployment.
* If you deploy iNethi on a public server, you need to specify the domain instead of ```inethilocal.net```.
* The domain also needs to be set-up.
* We have a dedicated Wiki page describing the procedure which can be used as reference.

```bash
# Domain Configuration
INETHI_LOCAL_DOMAIN=inethilocal.net
```

# default_passwords.json
* This file contains default passwords which are substituted inside ```ansible/group_vars/all.yml```.
* They can also be directly referenced inside Ansible tasks.
* For instance lets look at RADIUSdesk's values in ```ansible/group_vars/all.yml```.
```yaml
# RADIUSdesk Configuration
RADIUSDESK_DB_NAME: "radiusdesk"
RADIUSDESK_DB_USER: "radiusdesk"
RADIUSDESK_DB_PASSWORD: "{{ vault_radiusdesk_db_password }}"
RADIUSDESK_DB_ROOT_PASSWORD: "{{ vault_radiusdesk_db_root_password }}"
```
* This was taken from ```default_passwords.json```.
```json
{
  "vault_default_admin_password": "CHANGE_ME_PRODUCTION_PASSWORD",
  "vault_mysql_root_password": "CHANGE_ME_MYSQL_ROOT_PASSWORD",
  "vault_mysql_password": "CHANGE_ME_MYSQL_PASSWORD",
  "vault_keystore_password": "CHANGE_ME_KEYSTORE_PASSWORD",
  "vault_conf_master_password": "CHANGE_ME_CONF_MASTER_PASSWORD",
  "vault_moodle_password": "CHANGE_ME_MOODLE_PASSWORD",
  "vault_grafana_admin_password": "CHANGE_ME_GRAFANA_PASSWORD",
  "vault_auth_combination_hash": "$apr1$g1l98bst$jdtcw24uRq/wIEcfFRCQY0",
  "vault_azuracast_mysql_password": "CHANGE_ME_AZURACAST_MYSQL_PASSWORD",
  "vault_azuracast_mysql_root_password": "CHANGE_ME_AZURACAST_ROOT_PASSWORD",
  "vault_azuracast_letsencrypt_email": "admin@inethilocal.net",
  "vault_wordpress_db_password": "CHANGE_ME_WORDPRESS_DB_PASSWORD",
  "vault_wordpress_db_root_password": "CHANGE_ME_WORDPRESS_ROOT_PASSWORD",
  "vault_radiusdesk_db_password": "CHANGE_ME_RADIUSDESK_DB_PASSWORD",
  "vault_radiusdesk_db_root_password": "CHANGE_ME_RADIUSDESK_ROOT_PASSWORD"
}
```
* You are thus encouraged to update these default values to make your install more secure.

# all.yml
* The ```ansible/group_vars/all.yml``` file contains variables which are global and can be accessed from any of the Ansible task files.
* You can also append items to it should you expand upon the iNethi installer.
```yaml
# Global configuration for iNethi platform
# This file contains all common variables used across roles

# Environment Configuration
ENVIRONMENT: "production"

# Network Configuration
BRIDGE: "inethi-bridge-traefik"
INETHI_LOCAL_DOMAIN: "inethilocal.net"

# Data Storage Configuration
DATA_MOUNT: "/mnt/data"
SHARE_VOLUME: "/mnt/data/share"

# Shared Volume Paths (used by multiple services)
NEXTCLOUD_RSHARE_VOLUME: "/mnt/data/share/Rshare"
NEXTCLOUD_RVIDEO_VOLUME: "/mnt/data/share/Rvideo"
NEXTCLOUD_RPHOTO_VOLUME: "/mnt/data/share/Rphoto"
NEXTCLOUD_RMUSIC_VOLUME: "/mnt/data/share/Rmusic"

# Timezone Configuration
TIMEZONE: "Africa/Johannesburg"

# User/Group Configuration
PUID: "1000"
PGID: "1000"

# Certificate Configuration
CRON_SCHEDULE: "*/30 * * * *"
UPDATE_SCRIPT: "/mnt/data/cert-update/update_certificate.sh"

# Traefik Configuration
HOST_NAME: "traefik"
INFLUXDB_PORT: "8086"

# Production Security Settings
LOG_LEVEL: "INFO"
ENABLE_DEBUG_MODE: false
SKIP_SSL_VERIFICATION: false
ENABLE_FIREWALL: true
ENABLE_SSL_STRICT: true
ENABLE_MONITORING: true
ENABLE_LOGGING: true

# Default Service Configuration
DEFAULT_ADMIN_USER: "inethi"
DEFAULT_ADMIN_PASSWORD: "{{ vault_default_admin_password }}"

# Database Configuration
MYSQL_ROOT_PASS: "{{ vault_mysql_root_password }}"
MYSQL_PASS: "{{ vault_mysql_password }}"

# Keycloak Configuration
KEYSTORE_PASS: "{{ vault_keystore_password }}"
KEYCLOAK_ADMIN_USER: "admin"
CONF_MASTER_PASSWORD: "{{ vault_conf_master_password }}"
KEYCLOAK_USER: "inethi"

# Moodle Configuration
MOODLE_USERNAME: "inethi"
MOODLE_PASSWORD: "{{ vault_moodle_password }}"

# Grafana Configuration
GF_SECURITY_ADMIN_USER: "inethi"
GF_SECURITY_ADMIN_PASSWORD: "{{ vault_grafana_admin_password }}"

# Authentication Configuration
AUTH_COMBINATION: "inethi:{{ vault_auth_combination_hash }}"

# Azuracast Configuration
AZURACAST_MYSQL_USER: "azuracast"
AZURACAST_MYSQL_PASSWORD: "{{ vault_azuracast_mysql_password }}"
AZURACAST_MYSQL_ROOT_PASSWORD: "{{ vault_azuracast_mysql_root_password }}"
AZURACAST_LETSENCRYPT_EMAIL: "{{ vault_azuracast_letsencrypt_email }}"

# WordPress Configuration
WORDPRESS_DB_NAME: "wordpress"
WORDPRESS_DB_USER: "wordpress"
WORDPRESS_DB_PASSWORD: "{{ vault_wordpress_db_password }}"
WORDPRESS_DB_ROOT_PASSWORD: "{{ vault_wordpress_db_root_password }}"
MARIADB_ROOT_PASSWORD: "{{ vault_wordpress_db_root_password }}"
MARIADB_USER: "inethi"
MARIADB_PASSWORD: "{{ vault_wordpress_db_password }}"
MARIADB_DATABASE: "inethi"

# Nextcloud Configuration
NEXTCLOUD_DB_NAME: "inethi_nextcloud"
NEXTCLOUD_DB_USER: "inethi"

# RADIUSdesk Configuration
RADIUSDESK_DB_NAME: "radiusdesk"
RADIUSDESK_DB_USER: "radiusdesk"
RADIUSDESK_DB_PASSWORD: "{{ vault_radiusdesk_db_password }}"
RADIUSDESK_DB_ROOT_PASSWORD: "{{ vault_radiusdesk_db_root_password }}"

# Jellyfin Configuration
JELLYFIN_CONFIG_PATH: "/mnt/data/jellyfin/config"
JELLYFIN_TV_PATH: "/mnt/data/jellyfin/tvseries"
JELLYFIN_MOVIES_PATH: "/mnt/data/jellyfin/movies"
JELLYFIN_LIBRARY_PATH: "/mnt/data/jellyfin/library"

# Kiwix Configuration
KIWIX_DATA_PATH: "/mnt/data/kiwix"

# Splash Configuration
SPLASH_PATH: "/mnt/data/splash"

# Monitoring Configuration
PROMETHEUS_PATH: "/mnt/data/prometheus"
GRAFANA_PATH: "/mnt/data/grafana"
INFLUXDB_PATH: "/mnt/data/influxdb"
TRAEFIK_PATH: "/mnt/data/traefik"

# Open5GS (NAS)
nas_captive_portal_user: captive-portal
nas_install_root: /opt/captive-portal
nas_config_root: /etc/captive-portal
nas_state_root: /var/lib/captive-portal
nas_log_root: /var/log/captive-portal
nas_local_files_root: "{{ playbook_dir }}/files/captive-portal"


# Open5GS-NMS
nms_repo: "https://github.com/paulmataruso/open5gs-nms"
nms_dir: /opt/open5gs-nms
nms_user: "{{ ansible_user }}"
nms_cookie_secure: "false"
nms_first_run_password: "testing123"

# Set this to true when it is an online server (instead of local)
# Set this to false when it is a local server
INETHI_ONLINE: false

# HETZNER_API_TOKEN
LETSENCRYPT_DNS_01_PROVIDER : "hetzner"
LETSENCRYPT_DNS_01_EMAIL    : "your_email_here@gmail.com"
LETSENCRYPT_DNS_01_API_TOKEN: "YOUR_TOKEN_HERE"

```

## Variables you might need to change in all.yml

### Install on public server
* You need to make sure the following is set when deploying iNethi on a public server.
* Use the following as reference and adapt to your environment.
```bash

INETHI_LOCAL_DOMAIN: "YOUR_DOMAIN_HERE"

# Set this to true when it is an online server (instead of local)
# Set this to false when it is a local server

INETHI_ONLINE: true

# HETZNER_API_TOKEN
LETSENCRYPT_DNS_01_PROVIDER : "hetzner"
LETSENCRYPT_DNS_01_EMAIL    : "your_email_here@gmail.com"
LETSENCRYPT_DNS_01_API_TOKEN: "YOUR_TOKEN_HERE"

```


# production.yml
* When you run the iNethi installer it creates an encrypted vault file (```vault/production.yml```) which contains the encrypted password values taken either from ```default_passwords.json``` or from the user's interactive input.
* This file is then decrypted by using the vault password which sits inside the hidden ```.vault_password``` file.
* You can inspect the contents of the production.yml vault with the following commands:
```bash
# List variable names inside (without showing values)
ansible-vault view ansible/vault/production.yml \
  --vault-password-file .vault_password | grep -oE '^[a-zA-Z_][a-zA-Z0-9_]*'

# Decrypt to a temp file to inspect (delete afterwards!)
ansible-vault decrypt ansible/vault/production.yml \
  --vault-password-file .vault_password \
  --output /tmp/prod_decrypted.yml
cat /tmp/prod_decrypted.yml
shred -u /tmp/prod_decrypted.yml

# Re-encrypt if you edited in place
ansible-vault encrypt ansible/vault/production.yml \
  --vault-password-file .vault_password
```
