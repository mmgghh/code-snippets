# Code Snippets: Bash for restricted SSH account administration

This repository contains one Bash script for Linux administrators reviewing how bulk SSH account provisioning works on an Ubuntu host.

[`generate-limited-ssh-users.sh`](script/generate-limited-ssh-users.sh) creates local users and RSA key pairs, adds restrictions to their authorized keys, and uses `debootstrap` to prepare an Ubuntu 20.04 filesystem under `/home/jails`.

## Inspect the script

Clone the repository and check the syntax with Bash. This example requires Git and Bash and leaves system accounts unchanged.

```bash
git clone https://github.com/mmgghh/code-snippets.git
cd code-snippets
bash -n script/generate-limited-ssh-users.sh
```

Before considering deployment, review the account and credential handling. The script assumes root privileges and writes predictable passwords and private keys to `ssh_users.txt`. It prepares a chroot directory but leaves SSH server configuration to the administrator. The directory alone does not enforce a login restriction.
