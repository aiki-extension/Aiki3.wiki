
A VPS on Hetzner has been created to accommodate hosting the backend API and database.
 
---
 
## Users
 
5 users have been created.
 
- Users with root access: `<name1>`, `<name2>`, `<name3>` & `<name4>`
- Users with non-root access but GitHub access: `<name5>`

Names in <> are redacted and not the actual names

### Creating Users
 
1. Create the user with a home directory:
```bash
useradd -m -s /bin/bash <username>
```
 
- `-m` creates `/home/username`
- `-s /bin/bash` sets bash as their shell
2. Set their password:
```bash
passwd <username>
```
 
3. Add them to the sudo group:
```bash
usermod -aG sudo <username>
```
 
4. Allow user to run docker commands without sudo:
```bash
usermod -aG docker <username>
```
 
5. Verify:
```bash
# Check the user exists
id <username>
 
# Check their home directory was created
ls /home/
 
# Check they're in the sudo group
groups <username>
```
 
### Add Public SSH Key to User
 
```bash
mkdir -p /home/<username>/.ssh
chmod 700 /home/<username>/.ssh
touch /home/<username>/.ssh/authorized_keys
chmod 600 /home/<username>/.ssh/authorized_keys
chown -R <username>:<username> /home/<username>/.ssh
```
 
Paste the public key into `authorized_keys`.
 
### Disable Password Login in SSH Config
 
```bash
nano /etc/ssh/sshd_config
```
 
```
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
```
 
```bash
systemctl restart sshd
```
 
---
 
## Setting Up a Firewall
 
The firewall helps block unwanted connections. By opening and closing certain ports, it secures the server against threat actors.
 
```bash
sudo apt install ufw
sudo ufw allow OpenSSH
sudo ufw enable
```
 
---
 
## Setup fail2ban
 
First, install fail2ban:
 
```bash
sudo apt install fail2ban
```
 
Then enable it:
 
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```
 
Then apply this config:
 
```bash
sudo nano /etc/fail2ban/jail.local
```
 
```ini
[sshd]
enabled = true
port = ssh
maxretry = 5
bantime = 1000h
findtime = 10m
```
 
This results in a maximum of 5 retries before a ban of 1000 hours is applied.
 
---
 
## Environment Variables
 
| Variable | Description |
|---|---|
| `DEPLOY_HOST` | Hostname used to SSH into the server, e.g. `<ip>`. |
| `DEPLOY_USER` | SSH username for the user login. |
| `VPS_PRIVATEKEY` | Private SSH key for `DEPLOY_USER`. The corresponding public key must be in the user's `~/.ssh/authorized_keys`. |
| `DOCKERHUB_USERNAME` | Username for the DockerHub account. |
| `DOCKERHUB_TOKEN` | DockerHub access token. |
| `PROD_POSTGRES_USER` | Username for the PostgreSQL database. |
| `PROD_POSTGRES_PASSWORD` | Password for the PostgreSQL database. |
| `PROD_POSTGRES_DB` | Database name for the PostgreSQL database. |
| `PROD_JWT_SECRET` | A secure JWT secret. Do not use `#` as it may cause interpolation issues. |
 
---
 
## Adding Domain and Certificate
 
Add ports `80` and `443` as inbound firewall rules, then add the certificate:
 
```bash
sudo certbot certonly --standalone -d zeeguu.dev -d www.zeeguu.dev
```
 
Check that auto-renewal is working:
 
```bash
sudo certbot renew --dry-run
```
 
Expected output:
 
```
Saving debug log to /var/log/letsencrypt/letsencrypt.log
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Processing /etc/letsencrypt/renewal/zeeguu.dev.conf
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Account registered.
Simulating renewal of an existing certificate for zeeguu.dev and www.zeeguu.dev
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Congratulations, all simulated renewals succeeded:
  /etc/letsencrypt/live/zeeguu.dev/fullchain.pem (success)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```