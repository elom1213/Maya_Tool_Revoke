# Maya_Tool_Revoke

Signed revocation list for JUN Maya tools (method C, kill switch).

- `revocation.json` is **auto-generated and signed** by the developer's private key.
  Do not edit it by hand: released tools verify its signature and ignore any tampered copy.
- Released tools fetch this file over HTTPS when they start. If a tool's `license_id`
  appears in `revoked`, that license stops working. `server_date` is the trusted "today"
  used to correct clock tampering and to measure the offline tolerance (7 days).
- Published from the private `JUN_License_Manager` repo:
  `python manager/revoke_cli.py add --id <license_id> --revoke-repo <this clone>`

This repository is public read-only. It contains no private keys and no personal data.
