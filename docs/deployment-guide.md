# Deployment Guide

This guide is based on the uploaded 57-page PKL report and the later VPS inspection recorded in this repository. It deliberately separates the **original implementation described in the report** from the **later VPS snapshot**. Do not combine paths, share names, versions, or ports from different stages.

Never publish passwords, private keys, API tokens, ZeroTier network/member IDs, private IP addresses, session cookies, or raw secret files.

## 1. Project Architecture

The project provides two access methods:

1. **Samba over ZeroTier:** a Windows client connects to the VPS through a private virtual network and opens the Samba share in File Explorer.
2. **SFTPGo WebClient:** a browser opens the file-server subdomain. Nginx reverse-proxies the request to the SFTPGo WebClient bound to loopback.

The original report describes Samba and SFTPGo using the same underlying storage through a SFTPGo Virtual Folder. The later VPS snapshot describes both services configured around the same directory using a newer path.

## 2. Keep the Two Deployment Stages Separate

| Component | Original implementation in PKL report | Later VPS snapshot in this repository (2026-12-27) |
|---|---|---|
| Samba share name | `[shared]` | `[fileshare]` |
| Shared path | `/srv/samba/shared` | `/srv/fileshare` |
| Samba account example | `smbuser` in group `fileshare` | Latest account/configuration should be read from the current VPS |
| SFTPGo deployment | Docker Compose | SFTPGo 2.8.0 service |
| SFTPGo version | `drakkan/sftpgo:v2.7.6` | 2.8.0 |
| WebClient listener | `127.0.0.1:8086` | `127.0.0.1:8080` |
| WebAdmin listener | `127.0.0.1:8087` | Not included in the public web route |
| Nginx upstream | `http://127.0.0.1:8086` | `http://127.0.0.1:8080` |
| Storage mapping | SFTPGo Virtual Folder `SambaShared` to `/srv/samba/shared` | SFTPGo root/home configured as `/srv/fileshare` |

The original report is the source for the Docker Compose configuration and initial Samba share. The later snapshot is the source for the current repository's latest service versions, paths, and listener. The exact migration/upgrade procedure between these two stages is not recorded; do not present either configuration as if it were the other.

## 3. Server Preparation

The report describes accessing the Ubuntu VPS through SSH:

```bash
ssh <SSH_USER>@<VPS_PUBLIC_IP>
```

Inspect the OS and current listeners before changing anything:

```bash
cat /etc/os-release
sudo ss -lntp
```

The report also checks Docker before using it:

```bash
dpkg -l | grep -E 'docker|containerd'
sudo systemctl status docker
sudo docker --version
sudo docker compose version
sudo docker run --rm hello-world
sudo docker ps -a
```

The report records these Docker checks, but it does not include a complete Docker Engine installation command sequence. If Docker is not already installed on a new host, follow the official Docker Engine and Compose installation documentation for that Ubuntu release instead of guessing commands from the report.

## 4. Install and Configure Samba — Original Report Configuration

### 4.1 Install Samba

The report uses:

```bash
sudo apt update
sudo apt install -y samba smbclient
smbd --version
sudo systemctl enable --now smbd
```

### 4.2 Create the shared group and directory

```bash
sudo groupadd --force fileshare
getent group fileshare

sudo mkdir -p /srv/samba/shared
sudo chown root:fileshare /srv/samba/shared
sudo chmod 2770 /srv/samba/shared
ls -ld /srv/samba/shared
```

The group ID is assigned by the host. Do not hard-code the example GID from the report; retrieve the actual value with `getent group fileshare`.

### 4.3 Create the Samba account

The report uses a system account without an interactive shell:

```bash
sudo useradd -M -s /usr/sbin/nologin -g fileshare smbuser
sudo smbpasswd -a smbuser
sudo smbpasswd -e smbuser
```

Enter the Samba password only at the interactive prompt. Do not place it in scripts or documentation.

### 4.4 Configure the share

Back up the configuration before editing:

```bash
sudo cp -a /etc/samba/smb.conf /etc/samba/smb.conf.backup
sudo nano /etc/samba/smb.conf
```

The report's share configuration is:

```ini
[shared]
   comment = Shared File Storage
   path = /srv/samba/shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = @fileshare
   force group = fileshare
   create mask = 0660
   directory mask = 2770
   force directory mode = 2770
   inherit permissions = yes
```

This is the report's share block, not a complete replacement for the global Samba configuration. Preserve the existing `[global]` section and the network restrictions actually used on the VPS. The report's design accesses Samba through ZeroTier and does not intend SMB/TCP 445 to be exposed publicly.

Validate and restart:

```bash
sudo testparm -s
sudo systemctl restart smbd
sudo systemctl is-active smbd
```

Test the share locally:

```bash
smbclient //127.0.0.1/shared -U smbuser
```

At the `smb:\\>` prompt, use `ls` to inspect the share and `exit` to leave.

## 5. Configure ZeroTier for Private Samba Access

The report's workflow is:

1. Ensure the ZeroTier client is installed on the VPS.
2. Join the VPS to the intended ZeroTier network.
3. Join the Windows client to the same network.
4. Authorize both devices in the ZeroTier controller.
5. Check the assigned virtual address/network on the VPS.
6. Use that private address to access the Samba share from Windows.

The report records this verification command:

```bash
sudo zerotier-cli listnetworks
```

The report does not provide a complete ZeroTier package installation command sequence. Use the official ZeroTier instructions for the Ubuntu release if setting up a new machine. Keep real Network IDs, member IDs, and assigned private addresses out of public documentation.

On Windows, open File Explorer and use the private address assigned to the VPS:

```text
\\<ZEROTIER_VPS_ADDRESS>\shared
```

Sign in with the Samba account when prompted.

## 6. Install SFTPGo with Docker — Original Report Configuration

This section reproduces the Docker-based SFTPGo setup documented in the PKL report. It is the **original report configuration**, not the later 2.8.0/8080 VPS snapshot.

### 6.1 Create configuration and data directories

```bash
sudo mkdir -p /opt/sftpgo/config
sudo mkdir -p /srv/sftpgo/data

sudo chown -R 1000:1000 /opt/sftpgo/config
sudo chown -R 1000:1000 /srv/sftpgo/data

sudo chmod 750 /opt/sftpgo/config
sudo chmod 750 /srv/sftpgo/data
```

### 6.2 Retrieve the Samba group ID

The report retrieves the GID dynamically and stores it in the Compose environment file:

```bash
FB_GID=$(getent group fileshare | cut -d: -f3)
echo "FILESHARE_GID=$FB_GID" | sudo tee /opt/sftpgo/.env
```

Check that the variable has a numeric value:

```bash
sudo cat /opt/sftpgo/.env
```

Keep this environment file private. It should not be committed to GitHub.

### 6.3 Create the Docker Compose file

Create `/opt/sftpgo/compose.yaml`:

```bash
sudo nano /opt/sftpgo/compose.yaml
```

The report's configuration is transcribed below. Check indentation carefully when creating the YAML file:

```yaml
services:
  sftpgo:
    image: drakkan/sftpgo:v2.7.6
    container_name: sftpgo
    restart: unless-stopped
    network_mode: host
    user: "1000:1000"
    group_add:
      - "${FILESHARE_GID}"
    environment:
      SFTPGO_COMMON__UMASK: "0007"

      # WebClient
      SFTPGO_HTTPD__BINDINGS__0__ADDRESS: "127.0.0.1"
      SFTPGO_HTTPD__BINDINGS__0__PORT: "8086"
      SFTPGO_HTTPD__BINDINGS__0__ENABLE_WEB_ADMIN: "false"

      # Reverse proxy
      SFTPGO_HTTPD__BINDINGS__0__PROXY_ALLOWED: "127.0.0.1/32"
      SFTPGO_HTTPD__BINDINGS__0__CLIENT_IP_PROXY_HEADER: "X-Forwarded-For"

      # WebAdmin
      SFTPGO_HTTPD__BINDINGS__1__ADDRESS: "127.0.0.1"
      SFTPGO_HTTPD__BINDINGS__1__PORT: "8087"
      SFTPGO_HTTPD__BINDINGS__1__ENABLE_WEB_CLIENT: "false"

      # SFTP listener bound to localhost
      SFTPGO_SFTPD__BINDINGS__0__ADDRESS: "127.0.0.1"

    volumes:
      - /opt/sftpgo/config:/var/lib/sftpgo
      - /srv/sftpgo/data:/srv/sftpgo/data
      - /srv/samba/shared:/srv/samba/shared
```

The report uses host networking, so the Compose file does not define a `ports:` mapping. WebClient and WebAdmin bind to loopback on separate ports. The SFTP binding is also configured for localhost; the report's port check includes 2022.

### 6.4 Validate and start the container

```bash
cd /opt/sftpgo
sudo docker compose config
sudo docker compose up -d
sudo docker ps
sudo docker logs sftpgo --tail=100
```

Check the listeners and the two web interfaces:

```bash
sudo ss -lntp | grep -E ':(8086|8087|2022)\b'
curl -I http://127.0.0.1:8086/web/client/
curl -I http://127.0.0.1:8087/web/admin/
```

Expected bindings for WebClient and WebAdmin are on `127.0.0.1`, not all network interfaces.

## 7. Configure SFTPGo WebAdmin and WebClient — Original Report Configuration

### 7.1 Open WebAdmin through SSH Tunnel

The report keeps WebAdmin off the public web route and accesses it through an SSH tunnel. From Windows PowerShell:

```powershell
ssh -N -L 8087:127.0.0.1:8087 <SSH_USER>@<VPS_PUBLIC_IP>
```

Keep that PowerShell window open. Then open this address in the local browser:

```text
http://127.0.0.1:8087/web/admin
```

Create the initial administrator if the SFTPGo setup page requests it.

### 7.2 Create the Samba Virtual Folder

In SFTPGo WebAdmin:

1. Open **Folders** or **Virtual Folders**.
2. Select **Add**.
3. Set the folder name to `SambaShared`.
4. Select the local filesystem provider.
5. Set the root directory to `/srv/samba/shared`.
6. Save the folder.

The report then creates a WebClient user and attaches the `SambaShared` Virtual Folder to that user. The user's own home directory must also exist and have suitable permissions. The report does not provide a reusable password and one must never be stored in this guide.

## 8. Configure DNS — Original Report Workflow

The report manages the domain through CloudBank and adds an IPv4 A record for the `files` subdomain.

1. Check the domain status and active nameservers in the domain dashboard.
2. Open DNS management for the active nameservers.
3. Add an A record with host/name `files`.
4. Set its content/address to the VPS public IPv4 address.
5. Save the record and allow DNS propagation.

Verify the lookup from Ubuntu:

```bash
dig +short files.prakerinsambaf.my.id
```

The returned address should match the configured public IPv4 address of the VPS. Do not publish the actual public/private addressing details unless intended.

## 9. Configure Nginx Reverse Proxy — Original Report Configuration

The report checks that Nginx is already active before creating a project-specific server block. This is important because the VPS was shared with other projects.

```bash
sudo systemctl is-active nginx
sudo nano /etc/nginx/sites-available/sftpgo.conf
```

The report's server block forwards the WebClient route to SFTPGo on `127.0.0.1:8086`. A sanitized transcription of the shown configuration is:

```nginx
server {
    listen 80;
    server_name files.prakerinsambaf.my.id;
    client_max_body_size 5G;

    location = / {
        return 302 /web/client/;
    }

    location / {
        proxy_pass http://127.0.0.1:8086;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;

        proxy_buffering off;
        proxy_request_buffering off;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

Enable and validate the site:

```bash
sudo ln -s /etc/nginx/sites-available/sftpgo.conf /etc/nginx/sites-enabled/sftpgo.conf
sudo nginx -t
sudo systemctl reload nginx
```

If the link already exists, do not create a duplicate. On a shared VPS, preserve other sites and avoid replacing the global Nginx configuration.

## 10. Configure HTTPS with Certbot

The report checks UFW and only allows web ports if the firewall is active. Preserve the SSH rule and any firewall policy used by other projects. SMB and internal SFTPGo ports are not intended for public access.

```bash
sudo ufw status
```

If UFW is active and the rules are not already present, allow HTTP and HTTPS:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Do not open TCP 445, 8086, or 8087 to the public internet.

Install Certbot and its Nginx plugin:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Issue and install the certificate for the file-server subdomain:

```bash
sudo certbot --nginx -d files.prakerinsambaf.my.id
sudo certbot certificates
```

Test the HTTPS route in a browser:

```text
https://files.prakerinsambaf.my.id
```

Inspect certificate hostname, SAN, issuer, and validity. Never publish the private key.

## 11. Cloudflare — Later VPS Snapshot

The uploaded PKL report documents CloudBank domain/DNS management and Certbot/Nginx HTTPS. The later repository snapshot additionally records Cloudflare proxying and the hostname-specific Configuration Rule `Strict TLS - File Server` set to Full (strict).

For the later VPS configuration:

1. Confirm the DNS record for `files.prakerinsambaf.my.id`.
2. Confirm the Cloudflare proxy state used by the deployed hostname.
3. Verify the hostname-specific rule matches exactly `files.prakerinsambaf.my.id`.
4. Confirm the rule is Active and uses Full (strict). The Configuration Rules editor may label this option “Strict”; Cloudflare documents the API value `strict` as Full (strict). This is different from the Enterprise-only Strict (SSL-Only Origin Pull) mode.
5. Confirm the origin certificate is valid and its SAN matches the hostname.

Do not describe Cloudflare as part of the original report's DNS provider workflow; it is a later documented layer.

## 12. Later VPS Snapshot — Current Repository Values

The latest VPS snapshot recorded in the repository on 2026-12-27 differs from the original report configuration:

| Item | Later observed value |
|---|---|
| OS | Ubuntu Server 22.04.5 LTS |
| Samba version | 4.15.13-Ubuntu |
| Samba share | `[fileshare]` |
| Samba path | `/srv/fileshare` |
| SFTPGo version | 2.8.0 |
| SFTPGo service/listener | `127.0.0.1:8080` |
| Nginx upstream | `http://127.0.0.1:8080` |
| HTTPS hostname | `files.prakerinsambaf.my.id` |
| Shared directory | `/srv/fileshare` |

For this later snapshot, the repository records the SFTPGo service as active and the command `sftpgo --version` returning 2.8.0. The uploaded report does not include the later installation/upgrade procedure that produced this 2.8.0/8080 state. Do not apply the original Docker Compose file unchanged to this later snapshot.

## 13. Verify Services and Client Access

For the original report profile:

```bash
sudo systemctl is-active smbd nginx
sudo docker ps
sudo ss -lntp | grep -E ':(80|443|445|8086|8087|2022)\b'
sudo testparm -s
```

For the later repository snapshot:

```bash
systemctl is-active smbd sftpgo nginx
sudo ss -lntp
sudo testparm -s
```

Client checks described in the report:

- Connect Windows and VPS to the same authorized ZeroTier network.
- Open `\\<ZEROTIER_VPS_ADDRESS>\shared` for the original report profile.
- Sign in to the SFTPGo WebClient through the HTTPS subdomain.
- Upload a harmless text file through WebClient.
- Confirm it appears in the Samba directory.
- Download a file through WebClient and open it on the client.

The latest repository evidence adds SHA-256 comparison in both directions. See `screenshots/05-file-integrity-sha256.png` and [Testing and Results](testing.md).

## 14. Backup and Restore Evidence

The repository records a backup/restore test for two sample files only. It is not a full VPS backup or disaster-recovery test. See `screenshots/09-backup-restore-test.png` and [Testing and Results](testing.md).

## 15. Security and Scope Notes

- Keep SMB/TCP 445 reachable only through the intended private network.
- Keep SFTPGo WebClient and WebAdmin listeners bound to loopback in the original Docker profile.
- Keep WebAdmin access through SSH Tunnel rather than exposing port 8087 publicly.
- Keep SFTPGo WebClient upstream bound to loopback behind Nginx.
- Never commit `.env`, passwords, API tokens, private keys, session cookies, ZeroTier IDs, or raw private configuration.
- Do not use `chmod 777` to solve shared-directory access issues.
- A permission test matrix was intentionally excluded from the project scope and is not claimed as completed.

## 16. Report Period

The PKL report states **Batam, December 2026**.
