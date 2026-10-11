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
* A couple of variables are worth highlighting



