# Opencode

Notes taken from the [Boot.dev](https://www.boot.dev) course.

## Agent Harness

### OpenCode Console

Open [OpenCode Console](https://opencode.ai/console/) and authenticate, then connect the client to to it with `/connect`.

Select a model with the `/models` command. The models you see are the ones enabled in the OpenCode console. You can enable free and paid models.

Apparently, OpenCode does not do the inference of open models directly, they do the testing of third-party providers and unify all those providers into a single account that measures spending across all models.

### The Unix Philosophy

Agent-friendly projects have:

- Robust test suites
- Strictly enforced styles, formatting, and (ideally) static typing
- Well-organized file structures
- Clear and consistent naming conventions
- Well-written code and a sane architecture

Slop goes in, slop comes out!

### OpenCode config

Configures the OpenCode agent, things like:
- Providers and models
- Permissions — what actions not allowed
- Agents
- MCP servers
- Context management

Per-project config files have precedence over the global config file. See [here](https://opencode.ai/docs/config).

Secrets can be included with substitutions.

###  CLI config

CLI- and TUI-specific preferences are stored in `cli.json`, things like:
- Theme choices
- Keybindings
- Diff display
- Scroll behavior

### Remove server

Run OpenCode server on any machine, access it from any other machine/phone over the internet.

Use Tailscale, instead of the default [Opentunnel](https://opentunnel.xyz/), to only expose the server to your tailnet, not the entire internet.

The server password does not encrypt the connection, Tailscale or Opentunnel do the encryption.

Use the following commands to set it up:

```sh
# Set a fixed server password (recommended for non-interactive clients)
opencode service set password 'a-long-secret'
# Check
opencode service get password

# Start Opencode server
opencode service start
# Check
opencode service status

# Expose the server through "Tailscale serve"
# `https://<machine-name>.tail3088b1.ts.net` → `http://127.0.0.1:49374`
tailscale serve --bg 49374

# Generate pairing links pointed at the Tailscale URL
opencode pair --url https://<machine-name>.tail3088b1.ts.net

# Connect from another device on the same Tailnet
# - Open the pairing link in a browser, or
# - In the mobile app, scan the code or enter `https://nuc-1.tail3088b1.ts.net` as the server address, or
# - From another CLI: `OPENCODE_PASSWORD='a-long-secret' opencode --server https://nuc-1.tail3088b1.ts.net`
```


## Models and Providers



