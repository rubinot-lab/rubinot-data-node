# rubinot-data-node

An egress node for a rubinot-data server. This repository holds the releases (binaries,
checksums), the Docker Compose kit and the systemd unit. The image is
`ghcr.io/rubinot-lab/rubinot-data-node`.

## What a node is

A rubinot-data server serves RubinOT game data to bots and sites. rubinot.com.br allows about one
request per second per IP address, so the server spreads its upstream requests over egress nodes:
small programs on other machines that fetch rubinot.com.br pages from their own IP address and send
the answers back. Each node adds about 0.9 requests per second.

A node only makes outgoing HTTPS connections. It asks the server for work (a long poll every 25
seconds), fetches the pages it is given, and posts the results. It keeps no data and needs no
inbound ports.

### Why it needs its own public IP

The server budgets requests per egress IP address, the address your node connects from. Two nodes
behind the same address share one budget, so a second node there adds nothing. Run one node per
public IP.

## Requirements

- One of:
  - any Docker host (Linux, macOS, Windows; amd64 or arm64), or
  - the standalone binary: Linux x64 or arm64 with glibc (Debian, Ubuntu, Fedora, ...; not Alpine),
    or macOS on Apple silicon.
- About 100 MB of RAM idle and up to about 200 MB under load; the `docker run` line, the compose file
  and the unit cap it at 256 MB. A 512 MB VPS is enough (without the optional solver).
- A public IP address of its own. A residential connection is preferred; datacenter addresses are
  more likely to be challenged by Cloudflare.
- No inbound ports, no port forwarding.
- From the server owner: either the server's registration key (when it allows self-registration) or a
  node id and token (below). The server's `/nodes` page says which one applies.

## Joining a server

There are two ways in. The server's `/nodes` page shows the exact commands for that server, its
version and the way it accepts nodes.

### Self-registration

Some servers turn on self-registration. Ask the owner for the server's registration key, set it as
`NODE_REGISTRATION_KEY` and leave `NODE_ID` and `NODE_TOKEN` empty: the first time the node starts it
registers itself and gets an id and a token, which it saves in `node-credentials.json` (mode 0600) in
its state folder, `NODE_STATE_DIR`: `/data` in the image (a volume in the compose file and in the
`docker run` line), `./data` otherwise (for the systemd unit, `/var/lib/rubinot-data-node/data`).
Restarts reuse it and do not need the key. Keep that folder: it is your node's identity. A file saved
for another server is refused; remove it to register elsewhere.

The key is a secret shared by the nodes of one server: do not post it in issues, logs or
screenshots. The node sends it only to `SERVER_URL`, only to register, and never logs it. Use an
`https://` URL.

A registered node serves real requests right away. The server checks a random share of its answers
against its own nodes; normal change between two fetches (players going online, a level gained) is
tolerated, and answers that differ only because the site changed its format never count against a
node. A node whose answers keep differing is **banned**, together with its IP address, for some days:
the server answers HTTP 403 with the code `node_banned`, and the node logs it and waits. The server
accepts one registration per IP address per day and only so many new nodes at a time; when it
refuses, the node logs why and tries again later on its own.

### Get a token

Otherwise, ask the owner of the server you want to help. They give you a node id, a token and the
server URL. The token is shown to them once; keep it private, do not post it in issues, logs or
screenshots.

## Quick start

Use the version the server runs (see "Versions" below); `<version>` is that tag, e.g. `2026.12.13`.

### docker run

```bash
docker run -d --name rubinot-data-node --restart unless-stopped --memory 256m \
  -v rubinot-data-node:/data \
  -e SERVER_URL=https://<server> \
  -e NODE_ID=<your-node-id> \
  -e NODE_TOKEN=<your-node-token> \
  ghcr.io/rubinot-lab/rubinot-data-node:<version>
docker logs -f rubinot-data-node
```

With self-registration, replace the `NODE_ID` and `NODE_TOKEN` lines with
`-e NODE_REGISTRATION_KEY=<your-registration-key>`. To keep a token or key out of your shell history, put the variables in a file and pass `--env-file <file>` instead of `-e`.

### docker compose

Copy `docker-compose.yml` and `.env.example` from this repository into a folder (each release
carries the same files, the second one as `env.example`), rename it to `.env`, fill it in
(`NODE_REGISTRATION_KEY` with self-registration, else `NODE_ID` and `NODE_TOKEN`; leave the others
empty), then:

```bash
docker compose up -d
docker compose logs -f node
```

### Binary and systemd (Linux)

```bash
V=<version>
ARCH=linux-x64            # or linux-arm64
curl -fLO https://github.com/rubinot-lab/rubinot-data-node/releases/download/$V/rubinot-data-node-$ARCH.tar.gz
curl -fLO https://github.com/rubinot-lab/rubinot-data-node/releases/download/$V/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
tar xzf rubinot-data-node-$ARCH.tar.gz
sudo install -m 0755 rubinot-data-node /usr/local/bin/

sudo curl -fL -o /etc/systemd/system/rubinot-data-node.service \
  https://github.com/rubinot-lab/rubinot-data-node/releases/download/$V/rubinot-data-node.service
sudo install -m 0600 /dev/stdin /etc/rubinot-data-node.env <<EOF
SERVER_URL=https://<server>
NODE_ID=<your-node-id>
NODE_TOKEN=<your-node-token>
EOF
# with self-registration, write NODE_REGISTRATION_KEY=<your-registration-key> instead of the id and token
sudo systemctl daemon-reload
sudo systemctl enable --now rubinot-data-node
journalctl -u rubinot-data-node -f
```

The unit runs the node as a throwaway unprivileged user (`DynamicUser=yes`) with a 256 MB memory
cap. The binary listens on port 3002 on all interfaces for `/health`; nothing needs to reach it
from outside, so keep that port closed in your firewall. The binary unpacks its TLS library to the
temp directory at start; if `/tmp` is mounted `noexec`, point `TMPDIR` at an executable directory.

### Binary (macOS)

Not every release has this binary. If the latest one does not, use Docker or an earlier release.

```bash
tar xzf rubinot-data-node-darwin-arm64.tar.gz
SERVER_URL=https://<server> NODE_ID=<your-node-id> NODE_TOKEN=<your-node-token> ./rubinot-data-node
SERVER_URL=https://<server> NODE_REGISTRATION_KEY=<your-registration-key> ./rubinot-data-node      # with self-registration
```

If macOS refuses to open it because it was downloaded with a browser, clear the quarantine flag
first: `xattr -d com.apple.quarantine rubinot-data-node`.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `SERVER_URL` | required | The server's URL, from the owner. |
| `NODE_ID` | | Your node id, from the owner. With self-registration: empty (the server picks one) or the id you would like. |
| `NODE_TOKEN` | | Your token, from the owner. Empty: the node registers itself (self-registration only). |
| `NODE_REGISTRATION_KEY` | | Self-registration: the server's registration key, from the owner. Used only to register; not needed once `node-credentials.json` exists. |
| `NODE_LABEL` | | Self-registration: a short name the owner sees, at most 60 characters. |
| `NODE_STATE_DIR` | `./data`, `/data` in the image | Self-registration: where `node-credentials.json` is kept. |
| `SOLVER` | `none` | `none`: no browser. `flaresolverr`: pass Cloudflare challenges with FlareSolverr (about 1 GB of RAM while solving). |
| `FLARESOLVERR_URL` | | FlareSolverr's URL, only with `SOLVER=flaresolverr` (compose: `http://flaresolverr:8191`, started with `docker compose --profile solver up -d`). |
| `NODE_PORT` | `3002` | Port of the local `/health`, `/readyz` and `/metrics` endpoints. |
| `UPSTREAM_MAX_CONCURRENCY` | `4` | Requests in flight at once (the compose file and unit set 2). |
| `UPSTREAM_MAX_RPS` | `0.9` | Requests per second this node sends to rubinot.com.br. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. |
| `RUBINOT_DATA_VERSION` | | Compose only: the image tag. |

## Versions and upgrades

Run the same version as the server. Releases use the server's CalVer tags (`YYYY.M.PATCH`), and the
same tag always speaks the same node protocol. When the server moves to a new node protocol, it
answers an older node with HTTP 409; the node logs `protocol mismatch` with both versions and keeps
waiting without doing work. Install the server's version and restart:

- docker run: remove the container and start it again with the new tag.
- compose: set `RUBINOT_DATA_VERSION` in `.env`, then `docker compose pull && docker compose up -d`.
- binary: install the new release over the old one, then `sudo systemctl restart rubinot-data-node`.

## Troubleshooting

- Logs: `docker logs rubinot-data-node`, `docker compose logs node` or
  `journalctl -u rubinot-data-node`. A healthy node logs `egress node listening`, then lease calls.
- `/health` on `NODE_PORT` (inside the container for Docker:
  `docker exec rubinot-data-node /nodejs/bin/node -e "fetch('http://localhost:3002/health').then((r) => r.text()).then(console.log)"`)
  shows the node id, the egress IP it learned, the solver mode, any 429 cooldown and any challenge
  backoff. `/readyz` answers 200 once the egress IP is known; the image's health check uses it.
- `protocol mismatch` / HTTP 409: wrong version, see above.
- `HTTP 401`: the id or token is wrong, or the token was revoked. Ask the owner. On a register
  call without a code it means the server does not accept self-registration: set `NODE_ID` and
  `NODE_TOKEN`. A
  self-registered node whose saved token stops working (revoked, or removed because it never
  connected) deletes `node-credentials.json` by itself, waits a minute and registers again, once;
  if that is refused too it stops with a message. The server accepts one registration per address
  per day.
- `server refused to register this node`: the log line carries the code.
  `registration_key_required`: set `NODE_REGISTRATION_KEY`. `registration_key_wrong`: it does not match
  the server's key; ask the owner for the current one. `ip_already_registered`:
  this address registered recently; reuse its saved credentials (keep the volume or state folder).
  `registration_full`, `register_rate_limited`: the server takes no new nodes right now; the node
  retries on its own. `ip_banned`: this address is banned.
- `banned` (HTTP 403, `node_banned`): the server found answers from this node that did not match
  its own. The node waits and asks again every few minutes; the ban ends on its own after some
  days.
- Challenge backoff: with `SOLVER=none`, when Cloudflare challenges your IP the server stops
  sending you work for 30 minutes, then for longer each time (up to 6 hours). This is expected on
  some datacenter addresses; the node retries by itself.
- 403 backoff: when rubinot.com.br refuses your IP with a few 403 answers in a row, the same backoff
  applies.
- 429: the site asked to slow down; the node pauses for the time it was given.

## What the node sees and sends

- It receives from the server: the paths of public rubinot.com.br pages and API calls to fetch
  (character, guild, highscore and similar public game data). A path can contain a character or
  guild name someone looked up; nothing else about the server's users reaches the node.
- It sends to rubinot.com.br: plain HTTPS GET requests for those paths, from your IP, with a
  browser-like TLS fingerprint and headers. No account, cookie or login of yours is used.
- It sends to the server: the response status, a few response headers and the body for each job,
  plus a short report: its egress IP, solver mode, whether it holds a Cloudflare clearance, and any
  cooldown.
- It asks `https://www.cloudflare.com/cdn-cgi/trace` for its own public IP every 10 minutes.
- It stores nothing on disk, except its credentials in `node-credentials.json` when it registered
  itself, and a Cloudflare clearance cookie in its working directory when `SOLVER=flaresolverr` is
  used.
- With self-registration the server keeps the IP address the node registered from, to enforce one
  registration per address and to ban an address whose node sent wrong answers.

## Stop and remove

```bash
docker rm -f rubinot-data-node                       # docker run
docker volume rm rubinot-data-node                   # docker run, its saved credentials
docker compose down -v                               # compose, with its volume
sudo systemctl disable --now rubinot-data-node       # binary
sudo rm /usr/local/bin/rubinot-data-node /etc/rubinot-data-node.env /etc/systemd/system/rubinot-data-node.service
```

When you stop for good, tell the owner so your token can be revoked. A self-registered node needs
nothing more: deleting its state folder or volume drops its credentials.

## Security

See [SECURITY.md](SECURITY.md).
