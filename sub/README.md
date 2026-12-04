# CHIPIK subscription

`vless.txt` — base64-encoded VLESS subscription (v2rayNG / v2rayN / Hiddify).
`vless-plain.txt` — same nodes in plain text.

When a relay dies, edit `vless-plain.txt`, regenerate `vless.txt`, and push:
```sh
base64 < sub/vless-plain.txt | tr -d '\n' > sub/vless.txt
```
Clients refresh automatically from GitHub Pages and mirrors.
