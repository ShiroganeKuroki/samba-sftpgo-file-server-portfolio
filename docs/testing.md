# Testing and Results

This document separates observed service configuration from end-to-end functional tests. Only mark a test as successful after performing it and recording the evidence.

## Inspection Record

Inspection date: 2026-12-27

| Check | Method | Observed result | Status |
|---|---|---|---|
| Samba service process | `systemctl is-active smbd` | `active` | Passed (service status only) |
| SFTPGo service process | `systemctl is-active sftpgo` | `active` | Passed (service status only) |
| Nginx service process | `systemctl is-active nginx` | `active` | Passed (service status only) |
| Samba network binding | `ss -lntp` and `testparm -s` | Loopback and ZeroTier interface; TCP 445 | Inspected; `screenshots/06-server-listeners.png` |
| SFTPGo listener | `ss -lntp` | `127.0.0.1:8080` | Inspected; `screenshots/06-server-listeners.png` |
| Nginx listeners | `ss -lntp` | TCP 80 and 443 | Inspected; `screenshots/06-server-listeners.png` |
| Nginx upstream | `nginx -T` | `http://127.0.0.1:8080` | Inspected |
| Public web response | `curl -sS -I https://files.prakerinsambaf.my.id/` | HTTP/2 302 redirect to `/web/client/`; response identifies Cloudflare | Observed |
| HTTPS certificate | Inspect the origin certificate with OpenSSL and record subject, issuer, validity, and SAN. | CN/SAN cover `files.prakerinsambaf.my.id`; certificate is within its validity period. | CN and SAN match the file-server hostname; Let's Encrypt YR2; valid 13 Dec 2026–13 Mar 2027. Verified in `screenshots/07-https-valid.png`. |
| Cloudflare SSL/TLS mode | Cloudflare Configuration Rules dashboard | Hostname-specific `Strict TLS - File Server` rule uses the dashboard option “Strict” (Cloudflare Configuration Rules API value `strict`, corresponding to Full (strict)); Active status confirmed separately by project author | Inspected; `screenshots/08-cloudflare-full-strict.png` shows the rule condition and selected mode, but not the Active badge |
| ZeroTier client connection | Windows ZeroTier client screenshot | Connected indicator is visible for the intended network | Observed (`screenshots/02-zerotier-client-connected.png`) |
| Samba share access | Windows File Explorer screenshot | The Samba share opens and displays the two test files | Observed (`screenshots/03-samba-final-result-windows.png`) |
| SFTPGo Web Client access | SFTPGo Web Client screenshot | Web Client displays the file listing | Observed (`screenshots/04-sftpgo-final-result.png`) |
| Cross-service file visibility | Compare the Samba and SFTPGo screenshots. | Both test filenames and non-zero sizes appear in both interfaces. | `uji-samba.txt` is 21 Bytes and `uji-sftpgo.txt` is 15 Bytes in SFTPGo; Windows Explorer rounds both to 1 KB. Observed in `screenshots/03-samba-final-result-windows.png` and `screenshots/04-sftpgo-final-result.png`. |
| SHA-256 integrity and download | Download the Samba-created test file from SFTPGo and compare its SHA-256; upload the SFTPGo-created test file and compare its SHA-256 through Samba. | Source and transferred file hashes match in both directions. | Both comparisons displayed `PASS`; source and destination hashes match in each direction. Passed; `screenshots/05-file-integrity-sha256.png`. |
| VPS certificate expiry and hostname | `sudo certbot certificates` and OpenSSL SNI/hostname verification. | Certificate is in date, SAN matches `files.prakerinsambaf.my.id`, and OpenSSL returns `Verify return code: 0 (ok)`. | Supplied Certbot/OpenSSL output and screenshot 07 show CN/SAN `files.prakerinsambaf.my.id`, Let's Encrypt YR2, valid 13 Dec 2026–13 Mar 2027. Origin verification passed. |
| Shared storage configuration | Samba share config and SFTPGo root/home setting | Both configured as `/srv/fileshare` | Confirmed by project author |

## Functional Test Log

The table below distinguishes observed evidence from tests not performed. This project does not include a separate user-permission test; the documentation describes the configured architecture without claiming a permission matrix was tested.

| Test case | How to perform the test | Expected result | Actual result | Status / evidence |
|---|---|---|---|---|
| ZeroTier client connectivity | Connect the authorized client to the intended ZeroTier network; verify that the client shows the connected state. | The authorized client joins the intended private network. | Windows ZeroTier UI shows the network connected. | Observed; `screenshots/02-zerotier-client-connected.png` |
| Samba share access | From Windows, open the `fileshare` share through the private ZeroTier connection. | The share opens and displays its directory listing. | File Explorer displays `uji-samba.txt` and `uji-sftpgo.txt`. | Observed; `screenshots/03-samba-final-result-windows.png` (the latest version has the private IP obscured) |
| Samba network restriction | Inspect the Samba bind/allow rules and listener addresses. | Samba listens only on the intended loopback and private-network interfaces. | Configuration was inspected; an external-client denial test was not performed. | Configuration evidence: `screenshots/06-server-listeners.png`; no external denial claim |
| SFTPGo Web Client access | Open the configured HTTPS hostname and reach the SFTPGo Web Client. | The Web Client opens and displays the user's file listing. | SFTPGo Web Client displays `uji-samba.txt` and `uji-sftpgo.txt`. | Observed; `screenshots/04-sftpgo-final-result.png` |
| Non-empty test files | Confirm that `uji-samba.txt` and `uji-sftpgo.txt` are not empty and appear in both listings. | Both sample files have non-zero sizes and appear in both interfaces. | SFTPGo shows 21 Bytes and 15 Bytes; Windows Explorer shows 1 KB for each due to rounded display. | Observed; `03-samba-final-result-windows.png` and `04-sftpgo-final-result.png` |
| SHA-256 integrity in both directions | Download the Samba-created file from SFTPGo and compare its hash; upload the SFTPGo-created file and compare its hash through Samba. | Both source/destination hash pairs match. | Both comparisons returned `PASS`; matching source and destination hashes are visible. | Passed; `screenshots/05-file-integrity-sha256.png` |
| Cross-service visibility | Compare the two final directory listings after creating `uji-samba.txt` through Samba and `uji-sftpgo.txt` through SFTPGo. | Both non-empty files appear in both service interfaces. | Both filenames appear in both interfaces; SFTPGo reports 21 Bytes and 15 Bytes respectively. | Observed; `screenshots/03-samba-final-result-windows.png` and `screenshots/04-sftpgo-final-result.png` |
| Full (strict) origin prerequisites | Inspect the origin certificate and run `openssl s_client` against the local Nginx TLS listener with SNI and hostname verification. | Certificate is in date, SAN matches, the chain verifies, and OpenSSL reports `Verify return code: 0 (ok)`. | Local origin checks passed; Cloudflare rule was confirmed Active with Full (strict). | Verified from supplied output and dashboard confirmation |
| Cloudflare rule screenshot | Inspect the hostname condition and selected SSL/TLS mode in Configuration Rules. | Rule targets `files.prakerinsambaf.my.id` and uses Strict / Full (strict). | Hostname condition and Strict mode are visible; Active status is not shown in this screenshot. | `screenshots/08-cloudflare-full-strict.png`; Active status confirmed separately |
| Backup and restore | Archive `uji-samba.txt` and `uji-sftpgo.txt`, list the archive, restore both into a temporary directory, and compare with `cmp`. | Both restored files match their originals. | Both `cmp` checks printed `PASS`. The test covered two sample files, not a full VPS backup. | Passed; `screenshots/09-backup-restore-test.png` |

## Evidence

Store redacted screenshots in `../screenshots/` and reference their filenames in the Evidence column. The repository's current image inventory is listed in the root [README](../README.md).

Do not include real user documents, passwords, tokens, private keys, session cookies, network IDs, or unredacted private addresses.
