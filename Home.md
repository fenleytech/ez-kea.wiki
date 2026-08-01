# EZ-KEA

A web UI for ISC Kea DHCP — so you can stop editing Kea JSON by hand.

Install it next to Kea; it finds the config your daemons are actually running
and lets you manage subnets, pools, reservations, prefix delegation, DHCP
options and the HA hook through forms. It also indexes your Kea logs so you can
answer "who had this address three weeks ago" without grepping gzipped
archives.

If you're just getting started, the [README](https://github.com/fenleytech/ez-kea)
covers installing and running it in about a minute. These pages cover
everything past that point.

## Guides

- **[Installation](Installation)** — systemd, reverse proxies, and Docker-based Kea
- **[Deployment Scenarios](Deployment-Scenarios)** — how EZ-KEA decides between LIVE and DEMO mode
- **[Configuration Reference](Configuration-Reference)** — every environment variable and UI override
- **[Security Hardening](Security-Hardening)** — what to do before exposing it
- **[High Availability](High-Availability)** — configuring Kea's HA hook
- **[Testbed](Testbed)** — containerized Kea for end-to-end testing
- **[Licensing](Licensing)** — what's free, when you need to pay, and license keys

## Quick answers

**Where does EZ-KEA store its own settings?**
Kea daemon paths and commands go in `ez-kea-settings.json` inside your data
directory. Users, 2FA secrets, the license key, and SMTP settings go in a
SQLite database (`ez-kea.db`) alongside it.

**Does EZ-KEA need to run on the same host as Kea?**
Yes, for auto-discovery and reloads. It reads `/proc` to find running daemons
and edits config files on local disk. A Docker-based Kea on the same host works
via `docker exec` — see [Installation](Installation).

**Will it break my running DHCP server?**
Edits are written to the config file; nothing takes effect until you apply
them. You can back up, restore, and syntax-check from the UI before applying.

**Is it free?**
Free and unlimited for noncommercial use — homelabs, personal networks, hobby
projects, and use by charities, schools, and government bodies. Commercial use
requires a commercial license: **$500/year per production deployment**, with
volume pricing for multiple deployments and a free 30-day evaluation. See
[Licensing](Licensing).

**What happens at 100 leases?**
Nothing, functionally. An unlicensed install past 100 active leases shows an
informational banner, and that's the whole of it — licensing never blocks,
degrades, or expires anything in EZ-KEA. See [Licensing](Licensing).
