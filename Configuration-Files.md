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


