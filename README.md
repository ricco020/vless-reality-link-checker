# VLESS REALITY link checker

Paste a `vless://` share link and see every field decoded (`pbk`, `sid`, `sni`, `fp`, `flow`, `type`, `encryption`), with checks for the faults that break REALITY:

- `pbk` not 43 base64url characters / 32 bytes (truncated X25519 public key)
- `sid` not hexadecimal, odd number of digits, or longer than 16
- `sni` missing or an IP address
- `flow=xtls-rprx-vision` on a transport other than TCP (RAW)
- missing `fp` (uTLS fingerprint), unknown `encryption`

It also prints the matching Xray client outbound JSON.

Live: https://ricco020.github.io/vless-reality-link-checker/

Everything runs client-side. Nothing is sent anywhere. The checker cannot see the server side (`shortIds`, `serverNames`, private key), so a link that passes can still be refused by a mismatched server.

To generate a consistent server config, client config and link from the same keys: [VLESS + REALITY config generator](https://www.vpnsmith.com/en/tools/vless-reality-config-generator).

MIT licence.
