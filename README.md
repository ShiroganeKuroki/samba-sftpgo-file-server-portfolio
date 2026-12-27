# Samba + SFTPGo Integrated File Server

A school internship project demonstrating two ways to access shared files on Ubuntu Server:

- **Samba over ZeroTier** for private-network access from Windows or Linux.
- **SFTPGo Web Client** for browser-based file management behind Nginx and Cloudflare.

The repository is a **project portfolio and implementation record**. It contains architecture diagrams, deployment notes, test results, and screenshots. It is not a one-command installer or a complete infrastructure-as-code deployment.

## Project at a glance

| Item | Recorded configuration |
|---|---|
| Project | Integrated Samba and SFTPGo file server |
| Environment | Ubuntu Server 22.04.5 LTS on a VPS |
| Samba | 4.15.13-Ubuntu |
| SFTPGo | 2.8.0 |
| Nginx | 1.18.0 (Ubuntu) |
| Private access | ZeroTier + SMB/TCP 445 |
| Browser access | Cloudflare → Nginx → SFTPGo |
| Shared directory | `/srv/fileshare` |
| Web hostname | `files.prakerinsambaf.my.id` |
| Runtime inspection | 27 December 2026 |

> **Important — two implementation stages:** The original December 2026 PKL report documents Samba share `[shared]` at `/srv/samba/shared` and SFTPGo `v2.7.6` via Docker Compose (WebClient `127.0.0.1:8086`, WebAdmin `127.0.0.1:8087`). The later VPS inspection records Samba share `[fileshare]` at `/srv/fileshare` and SFTPGo 2.8.0 at `127.0.0.1:8080`. These are different stages and must not be combined. The full migration procedure between them was not recorded.

## Architecture

![Samba and SFTPGo architecture](diagrams/architecture.svg)

The two services are configured to access the same `/srv/fileshare` directory in the later VPS snapshot:

1. An authorized client joins the ZeroTier private network and accesses the Samba share over SMB/TCP 445.
2. A browser connects to the web hostname over HTTPS. Cloudflare forwards the request to Nginx, which reverse-proxies to SFTPGo at `127.0.0.1:8080`.
3. Both services operate on the configured shared directory. Actual read/write access still depends on Linux ownership, group membership, filesystem permissions, Samba permissions, and SFTPGo account permissions.

The diagram's editable source is [`diagrams/architecture.mmd`](diagrams/architecture.mmd). More detail is in [Architecture](docs/architecture.md).

## Implementation and verification

The following later-runtime details were inspected on 27 December 2026:

- `smbd`, `sftpgo`, and `nginx` reported `active`.
- Samba was configured for loopback and the ZeroTier interface; its share was `[fileshare]` at `/srv/fileshare`.
- SFTPGo listened on `127.0.0.1:8080`; Nginx proxied to that local address.
- The origin certificate matched `files.prakerinsambaf.my.id`, was issued by Let's Encrypt YR2, and passed local OpenSSL chain and hostname verification.
- The project owner confirmed that the hostname-specific Cloudflare rule was Active and set to Full (strict). A public request returned HTTP/2 302 to the SFTPGo Web Client route.

### Test evidence

| Test | Result | Evidence |
|---|---|---|
| Service status | Samba, SFTPGo, and Nginx reported active | [01](screenshots/01-server-services.png) |
| ZeroTier client | Windows client showed connected state | [02](screenshots/02-zerotier-client-connected.png) |
| Samba access | Windows File Explorer displayed both test files | [03](screenshots/03-samba-final-result-windows.png) |
| SFTPGo access | Web Client displayed the same two filenames | [04](screenshots/04-sftpgo-final-result.png) |
| File integrity | SHA-256 matched in both transfer directions | [05](screenshots/05-file-integrity-sha256.png) |
| Network listeners | Samba, SFTPGo, and Nginx listeners were inspected | [06](screenshots/06-server-listeners.png) |
| HTTPS certificate | Hostname, issuer, validity, and SAN were inspected | [07](screenshots/07-https-valid.png) |
| Cloudflare | Hostname-specific Cloudflare rule; dashboard label “Strict” corresponds to Full (strict) | [08](screenshots/08-cloudflare-full-strict.png) |
| Backup and restore | Two sample files restored and compared successfully | [09](screenshots/09-backup-restore-test.png) |

The SFTPGo screenshot reports `uji-samba.txt` as 21 Bytes and `uji-sftpgo.txt` as 15 Bytes. Windows Explorer rounds both values to 1 KB. The SHA-256 checks passed in both directions. The backup/restore test covered only these two sample files; it was **not** a full VPS backup or disaster-recovery test.

No permission test matrix, load test, stress test, or full disaster-recovery test is claimed.

## Documentation

- [Architecture and access flow](docs/architecture.md)
- [Original and later implementation notes](docs/implementation.md)
- [Deployment guide](docs/deployment-guide.md)
- [Testing and results](docs/testing.md)
- [Security notes](docs/security.md)

## Security and privacy

- Keep SMB/TCP 445 restricted to the intended private network. Do not expose Samba directly to the public internet.
- Keep the SFTPGo backend bound to loopback when Nginx is the public entry point.
- Do not commit passwords, API tokens, private keys, session cookies, private configuration exports, ZeroTier network/member IDs, or unredacted private IP addresses.
- Review every screenshot before publishing it. The screenshots in this repository have been prepared for portfolio use, but future evidence should be checked and redacted before committing.
- The security document is a checklist; it does not imply that every listed control has been independently tested.

## What this project demonstrates

- Ubuntu Server administration and service inspection.
- Samba configuration for private-network file sharing.
- SFTPGo configuration for browser-based file management.
- Nginx reverse proxy and HTTPS certificate verification.
- ZeroTier private networking.
- Cross-service file visibility and SHA-256 integrity verification.
- Technical documentation and evidence-based testing.

## Author

GitHub: [@ShiroganeKuroki](https://github.com/ShiroganeKuroki)

This repository is maintained as a school internship project portfolio.
