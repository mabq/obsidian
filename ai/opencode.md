# Opencode

Expose OpenCode server only to your Tailnet devices:

```sh
# Set a fixed server password (recommended for non-interactive clients)
opencode service set password 'a-long-secret'
# ...review the password with `opencode service get password`

# Start the Opencode server
opencode service start
# ...review the status with `opencode service status`

# Expose the server only to tailnet devices
# `https://<machine-name>.tail3088b1.ts.net` → `http://127.0.0.1:49374`
tailscale serve --bg 49374

# Generate pairing links pointed at the Tailscale URL
opencode pair --url https://<machine-name>.tail3088b1.ts.net

# Connect from another device on the tailnet
# - Open the pairing link in a browser, or
# - In the app, scan the code or enter `https://nuc-1.tail3088b1.ts.net` as the server address, or
# - From another CLI: `OPENCODE_PASSWORD='a-long-secret' opencode --server https://nuc-1.tail3088b1.ts.net`
```