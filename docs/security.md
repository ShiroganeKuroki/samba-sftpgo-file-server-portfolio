# Security Notes

- Keep SMB/TCP 445 restricted to the trusted private network. Do not expose Samba directly to the public internet.
- Expose only the web ports required by the deployment. Keep the SFTPGo backend port private when Nginx is intended to be the public entry point.
- Use a valid TLS certificate for HTTPS and renew it before expiry.
- Use strong, unique passwords and separate accounts with least-privilege permissions.
- Review filesystem ownership and permissions for both Samba and SFTPGo.
- Keep the operating system and server applications updated.
- Back up important configuration and data, while protecting backup access.
- Redact IP addresses, hostnames, usernames, emails, tokens, keys, and personal data where disclosure is not intended.
- Never commit `.env` files, private keys, passwords, access tokens, or unredacted configuration exports.

This document is a checklist, not a claim that every control has been implemented. Mark controls as completed only after verification.

## Screenshot Review Before Public Release

The latest ZeroTier screenshot has its network identifiers obscured, and the latest Windows Samba screenshot (03) has the private server IP obscured. Screenshot 07 now shows the file-server hostname and matching SAN. Continue to check all new screenshots for credentials, tokens, session cookies, private addresses, and personal files before publishing.
