# High Availability

EZ-KEA configures ISC Kea's High Availability hook (`libdhcp_ha.so`), which
lets two or three Kea servers share lease state over HTTP and fail over
automatically. See the Kea ARM's "High Availability" chapter and ISC's
"Kea HA Quickstart Guide" for the underlying behaviour.

Find it under **HA** in the navbar. DHCPv4 and DHCPv6 are configured
separately on the same page.

## What EZ-KEA writes

- The HA hook entry and everything in its `high-availability` block: mode,
  this server's name, timers and the peer list.
- `libdhcp_lease_cmds.so`, if it isn't loaded already. HA syncs leases with
  `lease4-get-page`/`lease6-get-page`, which only exist with lease_cmds. Without
  it both servers sit in `syncing`/`waiting` and answer no clients.
- Hook order as ISC requires: lease_cmds and flex_id before HA, forensic
  logging (legal_log) after.
- A `multi-threading` block turning on the HA hook's **dedicated HTTP
  listener**. Each server listens for its partner on its own peer URL. No Kea
  Control Agent is involved (it is deprecated in 3.0 and removed in 3.2).
- In **load-balancing** mode, every pool split in half between the two
  servers (see below).

Settings the form has no field for (TLS files, basic auth, thread counts, a
second HA relationship) are kept when you save.

## Peer URLs

Each peer's URL is where that server's HA hook listens, for example
`http://10.0.0.1:8001/`.

- **Use an IP address.** Kea's config check accepts a hostname, but the HA
  hook then refuses to load and the reload fails. EZ-KEA rejects hostnames.
- **Use a port no HTTP control socket on that server uses.** 8001 is
  conventional. EZ-KEA rejects a clash.
- Allow that port between the servers in any firewall.

## Both servers must see every client

List both servers as DHCP relay (helper) addresses on every router, or put
both servers on the clients' segment. The standby can only take over for
clients whose requests reach it.

## Keeping the peers' configs matching

ISC asks for the same config on every HA server apart from `this-server-name`
(and `interfaces-config` if the interfaces differ). Kea's HA hook syncs leases
between the servers, never config. EZ-KEA runs on one server and pushes its
config to the others, so you never edit JSON on a peer.

It talks to each peer's own Kea control API: Kea 3.x serves it over HTTP or
HTTPS straight from the DHCP daemon (`control-sockets`), with basic auth. No
Control Agent, SSH or second EZ-KEA is involved. Kea 2.x peers have no such
API; use **Config file** for them (below).

### Setting up a peer (once)

1. Install Kea 3.x on the peer.
2. On the HA page, fill in the peer's **Control API URL**, for example
   `http://10.0.0.2:8000/`: an IP address and a port other than its HA
   listener port (8000 is conventional). Leave it blank for this server.
   Save.
3. Under **Peer Config Sync**, download the peer's **One-time setup script**
   and run it on the peer as root:

   ```
   sudo sh ez-kea-bootstrap-<peer>-v4.sh
   ```

   It installs this server's config with `this-server-name` set to the peer,
   adds the control API on that address and port, writes the credential files
   (`/etc/kea/ez-kea-api-user` and `ez-kea-api-password`, mode 640; Kea 3.x
   refuses clear-text credentials in the config), runs `kea-dhcp4 -t`, keeps a
   copy of the old config, and restarts Kea. The script contains the API
   password, so delete it afterwards.
4. Allow the API port from this server to the peer in any firewall.

### Applying changes

**Apply Changes** (on any page, or on the HA card) now does this:

1. Tests the config here, then fetches each managed peer's running config and
   has the peer test the config it will get (`config-get`, `config-test`).
2. Loads it on every peer (`config-set`), before this server.
3. Reloads this server.
4. Saves the config to each peer's own config file (`config-write`), so a peer
   restart keeps it.

Each peer keeps its own `interfaces-config`, `lease-database`, `loggers` and
control sockets; only the rest comes from this server. If a peer refuses the
config, or can't load it (`config-test` doesn't load hook libraries or open
ports, so some problems only show up at step 2), or this server's reload
fails, the peers that were changed go back to the config they were running
and nothing is applied. You get one message saying which peer failed and why.

If a peer can't be reached, Apply stops and asks whether to apply on this
server only. Answer yes during an outage; that peer shows **Out of sync**
until you Apply again with it back.

### Sync status

**Peer Config Sync** shows each peer as:

| Status | Meaning |
| --- | --- |
| In sync | The peer runs exactly what EZ-KEA last pushed, and this server's config hasn't changed since. |
| Out of sync | Never pushed, this server's config changed since (Apply to push), or the peer's config was changed outside EZ-KEA. Apply puts it back. |
| Unreachable | The peer's control API didn't answer. |
| Error | The API answered but refused EZ-KEA (wrong credentials) or its TLS certificate didn't verify. Apply stops until it's fixed. |
| Not managed | No Control API URL. Load its config by hand. |

A push never changes a peer's control sockets, so changing a peer's Control
API URL (a new port, or switching to `https://`) means running its setup
script again. For HTTPS, put the peer's certificate, key and CA in
`/etc/kea/ez-kea-api.pem`, `ez-kea-api.key` and `ez-kea-ca.pem` before
running it.

The credentials EZ-KEA uses are generated for you. Change them under **Peer
Config Sync** only if you set up a peer's API yourself, then rerun each
peer's setup script. For an `https://` API URL, give EZ-KEA the CA file that
signed the peers' certificates.

### Peers EZ-KEA doesn't manage

**Config file** downloads this server's config with only `this-server-name`
changed. Load it on the peer and reload Kea there after every change.

## Load-balancing pools

In load-balancing both servers answer clients, so each must allocate from its
own addresses. EZ-KEA splits every pool (and DHCPv6 prefix pool) in half and
tags the halves with Kea's `HA_<primary-name>` and `HA_<secondary-name>`
classes. Without that, a dropped link between the servers lets both lease the
same address to different clients.

- New and edited subnets are split automatically. The edit page shows the
  whole range.
- A split you adjusted by hand is left as it is.
- Switching to another mode, or disabling HA, joins the halves back up.
- A pool with its own client classes, or a single address, can't be split;
  EZ-KEA warns and leaves it.

## Hook library path

Defaults to the Debian/Ubuntu ISC package location:

```
/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_ha.so
```

RPM-based installs typically use `/usr/lib/kea/hooks/libdhcp_ha.so`. The path
is an editable field rather than something EZ-KEA guesses, because getting it
wrong means the hook silently fails to load. Confirm the file exists on each
server before saving.

## Modes

| Mode | Behaviour |
| --- | --- |
| `hot-standby` | One server answers all traffic; the standby takes over on failure. |
| `load-balancing` | Both servers answer, splitting the client population. |
| `passive-backup` | The primary answers everything and pushes lease updates to backups, which never respond. |

## Peer roles

`primary`, `secondary`, `standby`, and `backup`. Valid combinations depend on
the mode, and EZ-KEA checks them: `load-balancing` uses primary plus secondary,
`hot-standby` uses primary plus standby, and `passive-backup` uses primary
plus one or more backups. Extra peers in the first two modes must be backups.

Peer names may contain letters, digits, `.`, `_`, and `-`. Duplicate names are
rejected.

## Timers

| Field | Meaning |
| --- | --- |
| Heartbeat Delay | Milliseconds between heartbeat probes to peers. |
| Max Response Delay | Milliseconds without a response before a peer is considered down. Must be at least 1. |
| Max Ack Delay | Milliseconds a client may wait before the partner is considered overloaded. |
| Max Unacked Clients | How many clients must go unanswered by the partner before the standby takes over. Default 10 (ISC's). 0 turns the check off, so the standby takes over whenever heartbeats stop, even if the partner is still serving clients. |

All four are validated as non-negative integers, and Max Response Delay must be
greater than Heartbeat Delay (ISC recommends a multiple of it). A form with any
error saves nothing at all rather than a partially-valid config.

The unacked-clients check relies on the `secs` field clients send. Clients
that always send 0 (some load generators, including `perfdhcp` by default)
never trigger a takeover.

## Live status

**Check Live Status** sends a single `ha-heartbeat` over the daemon's UNIX
control socket, so what you see is the running daemon's own view of the world —
not a re-read of the config file on disk. It runs when you press the button;
EZ-KEA does not poll in the background.

This requires a control socket to be configured in your Kea config and readable
by the EZ-KEA service account — `control-socket` on Kea 2.x, or the
`control-sockets` list on 3.0 and later. Either spelling is accepted. If the
socket is missing or unreachable, the status panel says so rather than
reporting a healthy state it can't verify.

For safety, the local control channel is restricted to a three-command
allowlist: `ha-heartbeat` and `status-get`, which only read state, plus
`config-reload`, which is how EZ-KEA applies changes on installs with no
`keactrl` (Kea 3.x from ISC's packages). Peers' APIs get only `config-get`,
`config-test`, `config-set`, `config-write`, `config-hash-get` and
`status-get`. There's no path through EZ-KEA to send arbitrary commands to
your DHCP daemons.

Note that EZ-KEA reads HA status and writes HA configuration. It does not drive
failover — there is no way to trigger maintenance mode, move scopes, or force a
resync from the UI.

## Disabling HA

Un-tick **Enable HA** and save. EZ-KEA removes the HA hook entry from
`hooks-libraries[]`, leaving your other hooks (and lease_cmds) in place, and
joins any load-balancing pool halves back up. As with any change,
this only takes effect once you apply the configuration and reload.
