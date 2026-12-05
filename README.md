# CrowdSec on prd-web-eu1-01

The bot and attack blocker for the sites on this server. CrowdSec reads
Caddy's access logs and spots what people don't do: scanning for
`/wp-login.php` or `.env`, guessing passwords, trying known exploits. It bans
those IPs for a while (4 hours by default). Caddy's bouncer asks CrowdSec
which IPs are banned and refuses them, before a site sees the request. It
also gets the community blocklist: IPs that other CrowdSec servers saw
attacking.

Search engines, social networks, LLM crawlers and CDNs are never banned: the
`crowdsecurity/whitelist-good-actors` collection lets them through, after
checking their reverse DNS (a bot that only *says* it is Googlebot gets no
pass). The sites must stay open to Googlebot, Meta and the LLM crawlers.

**If CrowdSec is down, Caddy lets everyone through.** The sites stay open;
only the blocking stops.

One CrowdSec per server, like Caddy and Authelia. It lives here, cloned once
to `/srv/crowdsec`.

## What is where

| | |
| --- | --- |
| `docker-compose.yml` | CrowdSec, on the network `crowdsec`. No ports published |
| `acquis.d/caddy.yaml` | which logs it reads: `/var/log/caddy/*.log`, Caddy's JSON format |
| `whitelists/my-whitelist.yaml` | addresses never banned: localhost, Tailscale, the office. In git |
| `.env` | the bouncer key (and the optional enrollment key). Made by `bin/setup`. **Not in git** |
| `bin/setup` | first run: the key and `/var/log/caddy` |

CrowdSec's settings and hub items live in the `crowdsec_config` volume. The
alerts and bans live in `crowdsec_data`.

## Install

Start it **before Caddy**: this stack creates the network `crowdsec`, and
Caddy's stack joins it as external.

```bash
git clone https://github.com/FrancescoCorbosiero/prd-web-eu1-01-crowdsec /srv/crowdsec
cd /srv/crowdsec
bin/setup                    # the bouncer key in .env, and /var/log/caddy
docker compose up -d
docker compose logs -f crowdsec     # wait for the collections to install, then Ctrl+C
docker compose exec crowdsec cscli bouncers list   # "caddy" is listed
```

### First days: simulation only

On a new server, start in simulation: CrowdSec detects and raises alerts,
but bans nobody. Look at the alerts for a couple of days (no real customer,
no good bot), then turn the bans on.

```bash
docker compose exec crowdsec cscli simulation enable --global
docker compose restart crowdsec
docker compose exec crowdsec cscli simulation status   # "global simulation: enabled"
```

Alerts in simulation show as `(simulated)` in `cscli alerts list`. When they
look right:

```bash
docker compose exec crowdsec cscli simulation disable --global
docker compose restart crowdsec
```

The setting lives in the `crowdsec_config` volume, so it survives restarts
and updates.

`bin/setup` prints a line for Caddy's `.env`:

```bash
CROWDSEC_BOUNCER_KEY=...
```

Paste it there, then apply it from Caddy's folder with
`docker compose build && docker compose up -d` (see Caddy's README). Not
`restart`: it would not read `.env` again. Caddy needs, on its side:

- the CrowdSec bouncer module, pointed at `http://crowdsec:8080` with that key;
- the network `crowdsec` (as external);
- its access log in JSON, one file for every site: `/var/log/caddy/access.log`
  (the `hardening` snippet each site imports);
- Cloudflare's ranges as trusted proxies, so the logs hold the visitor's IP
  and not Cloudflare's. See [Check the real IP arrives](#check-the-real-ip-arrives).

### Enroll in the console (optional)

[app.crowdsec.net](https://app.crowdsec.net) shows the alerts in a browser.
Copy the enrollment key from there, add it to `.env`, and recreate:

```bash
echo 'CROWDSEC_ENROLL_KEY=...' >> .env
docker compose up -d
```

Then accept the instance (`prd-web-eu1-01`) in the console.

## Day to day

From `/srv/crowdsec`, each command after `docker compose exec crowdsec`:

| To | Do |
| --- | --- |
| See who is banned | `cscli decisions list` |
| Detect but ban nobody (simulation) | `cscli simulation enable --global`, then `docker compose restart crowdsec`; `disable` to undo |
| Ban an IP by hand | `cscli decisions add --ip 1.2.3.4 --duration 24h --reason "manual"` |
| Unban an IP | `cscli decisions delete --ip 1.2.3.4` |
| See what was detected | `cscli alerts list` |
| Check Caddy is connected | `cscli bouncers list`: `caddy`, with a recent "Last API pull" |
| See what it reads and parses | `cscli metrics` |
| See why a log line matches (or not) | `cscli explain --file /var/log/caddy/access.log --type caddy` |
| Update the scenarios and parsers | `cscli hub update && cscli hub upgrade`, then `docker compose restart crowdsec` |
| Never ban an address | add it to `whitelists/my-whitelist.yaml`, then `docker compose up -d --force-recreate crowdsec` (not `restart`: the file is mounted on its own, and a restart keeps seeing the old one) |
| Update CrowdSec | change the tag in `docker-compose.yml`, then `docker compose pull && docker compose up -d`. Read the release notes first |
| See what happened | `docker compose logs crowdsec` |

Someone you know is locked out: `cscli decisions list` shows their IP and
why. Unban it, and if it's a fixed address of ours (the office, a partner
calling our webhooks), add it to the whitelist.

## Check the real IP arrives

Every visitor comes through Cloudflare. If Caddy logs Cloudflare's address
instead of the visitor's, CrowdSec would see Cloudflare as the attacker.
The `crowdsecurity/cdn-whitelist` (part of `whitelist-good-actors`) never
lets it ban Cloudflare's ranges, so the sites stay up, but nobody gets
banned either: the protection is off until Caddy logs the real IP again.

Now and then, and always after changing Caddy:

```bash
docker compose exec crowdsec cscli alerts list
```

No IP there may be Cloudflare's. Theirs start with `173.245.`, `103.21.`,
`103.22.`, `103.31.`, `141.101.`, `108.162.`, `190.93.`, `188.114.`,
`197.234.`, `198.41.`, `162.158.`, `104.16.` to `104.27.`, `172.64.` to
`172.71.`, `131.0.72.`, or `2400:cb00:`, `2606:4700:`, `2803:f800:`,
`2405:b500:`, `2405:8100:`, `2a06:98c0:`, `2c0f:f248:` (the full list:
[cloudflare.com/ips](https://www.cloudflare.com/ips/)).

If one shows up: unban it (`cscli decisions delete --ip ...`), then fix Caddy
so it trusts Cloudflare's ranges and logs the client IP.

## Troubleshooting

- **`run bin/setup first`:** `.env` has no `CROWDSEC_BOUNCER_KEY`. Run
  `bin/setup`.
- **Caddy won't start, network `crowdsec` not found:** start this stack first.
- **Nothing in `cscli metrics` under Acquisition:** no file matches
  `/var/log/caddy/*.log`. Check that Caddy writes there, and that the folder
  exists on the server.
- **Lines read but not parsed:** they aren't Caddy's JSON format. Try
  `cscli explain --type caddy` on one of them.
- **`caddy` missing from `cscli bouncers list`, or an old "Last API pull":**
  Caddy's key doesn't match `CROWDSEC_BOUNCER_KEY`, or Caddy isn't on the
  network `crowdsec`.
