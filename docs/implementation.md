# Implementation Notes

This file records the configuration that was inspected on the VPS. Keep secrets and private credentials out of this repository.

## Original Implementation Recorded in the PKL Report

The uploaded 57-page PKL report documents the original implementation sequence. Its configuration is distinct from the later VPS snapshot recorded above:

| Item | Original report configuration |
|---|---|
| Samba share | `[shared]` |
| Shared directory | `/srv/samba/shared` |
| Samba account | `smbuser`, member of group `fileshare` |
| SFTPGo deployment | Docker Compose |
| SFTPGo image | `drakkan/sftpgo:v2.7.6` |
| Container networking | Host networking |
| Container UID/GID | `1000:1000` with supplementary `fileshare` GID |
| WebClient | `127.0.0.1:8086` |
| WebAdmin | `127.0.0.1:8087`, accessed by SSH tunnel |
| Nginx upstream in the report | `http://127.0.0.1:8086` |
| SFTPGo shared-folder method | Virtual Folder named `SambaShared`, mapped to `/srv/samba/shared` |

The report's implementation steps and screenshots appear in Chapter III, pages 19–44 of the PDF. The latest runtime snapshot in this document was inspected on 2026-12-27 and records a later configuration: Samba `[fileshare]` at `/srv/fileshare`, and SFTPGo 2.8.0 listening at `127.0.0.1:8080`. The report does not describe the complete transition from the original Docker deployment to that later runtime, so this document does not infer or invent migration commands.

## Environment

The following versions were read from the VPS command line on 2026-12-27:

- Server OS: Ubuntu Server 22.04.5 LTS (Jammy Jellyfish)
- Hosting environment: VPS
- Samba version: 4.15.13-Ubuntu (`smbd --version`)
- SFTPGo version: 2.8.0 (`sftpgo --version`; build `bf7454b8`, dated 2026-12-08)
- Nginx version: 1.18.0 (Ubuntu) (`nginx -v`)

## Service Status and Listening Addresses

The following checks were run on 2026-12-27:

| Service | Status | Observed listener |
|---|---|---|
| Samba (`smbd`) | active | SMB/TCP 445 on loopback and the ZeroTier interface |
| SFTPGo | active | `127.0.0.1:8080` |
| Nginx | active | TCP 80 and 443 on IPv4 and IPv6 listeners |

SFTPGo is bound to loopback, and Nginx proxies requests to `http://127.0.0.1:8080`.

## Samba

Observed configuration summary:

- Global interface binding: `bind interfaces only = Yes`
- Interfaces: loopback and the ZeroTier interface
- Allowed hosts: loopback and the authorized ZeroTier subnet
- Share name: `[fileshare]`
- Share path: `/srv/fileshare`
- SMB listener: TCP 445

This keeps Samba's network access limited to the configured local and private-network interfaces. The exact private address and subnet are intentionally not published in this portfolio.

## SFTPGo

Observed runtime details:

- Service status: active
- Listening address: `127.0.0.1:8080`
- Browser requests are forwarded by Nginx to this local upstream.
- SFTPGo root/home directory: `/srv/fileshare`, confirmed by the project author.

The SFTPGo root/home directory is configured as `/srv/fileshare`, matching the Samba share path.

## Nginx

Observed configuration summary:

- Service status: active
- Server name: `files.prakerinsambaf.my.id`
- Listeners: TCP 80 and TCP 443
- Reverse-proxy upstream: `http://127.0.0.1:8080`
- The 443 listener is marked as Certbot-managed.
- `sudo certbot certificates` reported the certificate for `files.prakerinsambaf.my.id` as valid, expiring at `2027-03-13 03:58:56 UTC` (76 days remaining at inspection).
- `curl -sS -I https://files.prakerinsambaf.my.id/` returned `HTTP/2 302` with `location: https://files.prakerinsambaf.my.id/web/client/`.
- The response included `server: cloudflare`, indicating that the public request passed through the Cloudflare proxy.

The Certbot output confirms the certificate installed on the VPS is within its validity period. OpenSSL inspection confirmed CN and SAN match `files.prakerinsambaf.my.id`, the issuer is Let's Encrypt YR2, and the certificate is valid from 2026-12-13 03:58:57 UTC through 2027-03-13 03:58:56 UTC. Nginx references the Certbot `fullchain.pem`. A local origin test using `openssl s_client` with SNI, hostname verification, and certificate verification completed with `Verify return code: 0 (ok)` and negotiated TLS 1.3. The project author confirmed that the hostname-specific Cloudflare Configuration Rule `Strict TLS - File Server` is **Active** and set to **Full (strict)**. A public `curl -I` request returned `HTTP/2 302` to `/web/client/` through Cloudflare and did not show a 526 error. This is a positive post-configuration reachability check. The local certificate-chain and hostname checks also passed.

## ZeroTier

- Purpose: private connectivity between authorized clients and the VPS for Samba access.
- Samba is configured to bind to the ZeroTier interface.
- Do not publish the network ID, member IDs, private addressing details, or authorization credentials.

## Verification Status and Remaining Notes

- **Report preparation period:** December 2026.
- **SHA-256 integrity:** both test directions returned `PASS`. The Samba-created test file was downloaded from SFTPGo and compared with its source hash; the SFTPGo-created test file was compared with the copy visible through Samba. See `screenshots/05-file-integrity-sha256.png`.
- **Backup and restore:** both sample files were archived, restored to a temporary directory, and compared with `cmp`; both comparisons returned `PASS`. This verifies the two sample files only, not a complete VPS backup. See `screenshots/09-backup-restore-test.png`.
- **Certificate evidence:** updated screenshot 07 now shows Common Name `files.prakerinsambaf.my.id`, issuer Let's Encrypt YR2, validity 13 December 2026–13 March 2027, and SAN `DNS:files.prakerinsambaf.my.id`. This matches the earlier Certbot/OpenSSL record.
- **Permission matrix:** a separate permission test is outside the scope of this project evidence and is not claimed as completed.

## Client Evidence

Screenshots uploaded on 2026-12-27 provide evidence that the Windows ZeroTier client is connected, the Samba share opens in File Explorer, and the SFTPGo Web Client displays the same two non-empty test files. SFTPGo shows 21 Bytes and 15 Bytes, while Windows Explorer rounds both to 1 KB. The separate SHA-256 test returned matching hashes in both directions. A two-file backup and restore test also passed. See the evidence references in [Testing and Results](testing.md).

## Troubleshooting Record: HTTPS Origin Verification

The deployment's HTTPS route was checked at both the origin and public hostname:

1. Certbot showed the Let's Encrypt certificate was within its validity period.
2. OpenSSL hostname and certificate-chain verification against the local Nginx TLS listener returned `Verify return code: 0 (ok)` and negotiated TLS 1.3.
3. The project author confirmed the hostname-specific Cloudflare Configuration Rule was Active with Full (strict).
4. A public `curl -I` request returned HTTP/2 302 to the SFTPGo Web Client route through Cloudflare, without a 526 response.

These checks verify the reported TLS configuration and HTTP route. The uploaded SFTPGo screenshot demonstrates the Web Client file listing, while the SHA-256 evidence separately verifies the two tested file-transfer directions. The updated certificate screenshot now shows the SAN for the `files` hostname.

## Lessons Recorded

- Checking only whether a service is `active` is not enough to prove that a file-sharing workflow works. Client screenshots provide additional evidence of share access and directory listing.
- A shared directory configured in Samba and SFTPGo is not proof of working integration by itself. The two SHA-256 comparisons provide stronger evidence that the tested files retained their contents across both access paths.
