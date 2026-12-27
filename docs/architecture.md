# System Architecture

## Architecture Overview

The file server runs on an Ubuntu Server 22.04.5 LTS VPS and provides two access methods over one configured storage directory:

1. **Private network file sharing** through ZeroTier and Samba.
2. **Browser-based file management** through Cloudflare, Nginx, and SFTPGo.

Both Samba and the SFTPGo root/home directory are configured as `/srv/fileshare`. Uploaded client screenshots now show the same two filenames in both interfaces, demonstrating cross-service directory visibility. SFTPGo reports sizes of 21 Bytes and 15 Bytes, while Windows Explorer rounds both to 1 KB. The SHA-256 screenshot now records matching source and destination hashes in both test directions.

![Samba and SFTPGo architecture](../diagrams/architecture.svg)

## Components

| Component | Observed configuration / role |
|---|---|
| Windows/Linux client | Uses File Explorer or a file manager to access the Samba share. |
| Browser / Android client | Uses the SFTPGo Web Client. |
| ZeroTier | Private overlay network for authorized Samba clients. |
| Samba | Version 4.15.13; SMB/TCP 445; bound to loopback and the ZeroTier interface. |
| Samba share | `[fileshare]`, path `/srv/fileshare`. |
| Cloudflare | Proxies the web hostname. The hostname-specific Configuration Rule is Active with Full (strict), as confirmed by the project author. The screenshot's dashboard option “Strict” maps to the Configuration Rules API value `strict`, which Cloudflare documents as Full (strict). It is distinct from the Enterprise-only “Strict (SSL-Only Origin Pull)” mode. |
| Nginx | Version 1.18.0; listens on TCP 80 and 443 and reverse-proxies to SFTPGo. |
| SFTPGo | Version 2.8.0; listens on `127.0.0.1:8080`. |
| Shared storage | Both Samba and the SFTPGo root/home directory use `/srv/fileshare`. |

## Access Flow A: Samba over ZeroTier

1. A Windows or Linux client joins the authorized ZeroTier network.
2. The client connects to the VPS through its private ZeroTier interface.
3. The client accesses the Samba share `[fileshare]` over SMB/TCP 445.
4. Samba applies account and share-level permissions.
5. File operations target `/srv/fileshare`.

Samba is configured with `bind interfaces only = Yes`. Its configured interfaces are loopback and the ZeroTier interface, and its allowed hosts are loopback and the authorized ZeroTier subnet. The exact private address and subnet are intentionally omitted from this portfolio.

## Access Flow B: Browser through Cloudflare and Nginx

1. The user opens `https://files.prakerinsambaf.my.id` in a browser.
2. Cloudflare proxies the web request.
3. The hostname-specific Cloudflare Configuration Rule applies Full (strict). Its dashboard option is labeled “Strict”; this is the API value `strict` for Full (strict), not the separate Enterprise-only SSL-Only Origin Pull mode.
4. Nginx receives the origin connection on TCP 443 using the Certbot-managed Let's Encrypt certificate.
5. Nginx reverse-proxies the request to the local SFTPGo web service at `http://127.0.0.1:8080`.
6. SFTPGo authenticates the user and applies the configured account permissions.
7. File operations target the SFTPGo root/home directory, `/srv/fileshare`.

The certificate was inspected with Certbot and OpenSSL. The local origin TLS handshake passed certificate-chain and hostname verification with `Verify return code: 0 (ok)` and negotiated TLS 1.3. The hostname-specific Full (strict) rule was confirmed Active by the project author. In the rule editor screenshot, the option is labeled “Strict”, which Cloudflare maps to Full (strict). A public request returned HTTP/2 302 to `/web/client/` through Cloudflare without a 526 response.

## Shared Storage

Both services are configured to use the same directory:

| Service | Configured path |
|---|---|
| Samba share `[fileshare]` | `/srv/fileshare` |
| SFTPGo root/home directory | `/srv/fileshare` |

The shared path configuration does not by itself guarantee that every operation will work. Linux ownership, group membership, directory mode bits, ACLs, Samba share permissions, and SFTPGo user permissions determine which operations each account can perform.

The uploaded evidence shows `uji-samba.txt` and `uji-sftpgo.txt` in both the Windows Samba share and the SFTPGo Web Client. This demonstrates two-way filename visibility in the shared directory. The screenshots now show non-empty sizes: 21 Bytes for `uji-samba.txt` and 15 Bytes for `uji-sftpgo.txt` in SFTPGo. The SHA-256 comparisons passed in both directions, as recorded in [Testing and Results](testing.md). These tests cover the two sample files and do not constitute a stress or performance test.

## Security Notes

- Keep SMB/TCP 445 restricted to the trusted ZeroTier network and loopback.
- Keep the SFTPGo backend bound to loopback when Nginx is the public web entry point.
- Maintain the hostname-specific Cloudflare Full (strict) rule.
- Monitor Certbot certificate renewal and expiry.
- Apply least-privilege filesystem and application permissions to `/srv/fileshare`.
- Never publish passwords, private keys, API tokens, session cookies, or unredacted configuration exports.
