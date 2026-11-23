*English · [ภาษาไทย](README.th.md)*

# switch-wr — public demo

### ▶ [Open the demo](https://olay097056.github.io/switch-wr-demo/)

A full walkthrough of **switch-wr-tool**, a private internal tool that manages
a 74-switch Cisco campus fleet — nightly `write memory`, config backup, MAC-to-
port lookup, CDP topology, and WLC/AP tracking. Every sidebar tab here renders
its own view with live, synthetic data — this is not a screenshot gallery.

**Everything here is synthetic.** The real tool manages production network
equipment for a company, so its source stays private and its data never leaves
the building. The fleet in this demo was generated: hostnames, management IPs
and the zone layout are invented, drawn from a range the real fleet does not
use. What is faithful is the *shape* — 74 switches across 10 zones, the same
profile and connection mix — so the interface behaves the way it does in
production.

## What each tab does

**Dashboard** — fleet health ring, stat tiles, and per-zone switch cards
showing port usage, backup age, error and flap counts. Filter chips for
healthy / warnings / critical / stale backup, plus Cards, Heatmap Grid and a
schematic zone view. Search filters the fleet; selecting a switch opens its
synthetic rack inspector.

**3D Rack** — an illustrative cabinet view with selectable zones, switches and
sample ports. The inspector shows generated status and port details. Cabinet
positions, IPs and port values are synthetic; the page never connects to a
device. A theme control switches between the light and dark palettes.

**Switches** — the full 74-row inventory: host, zone, login profile,
connection type (telnet vs HTTP exec), WR-eligibility flag.

**Profiles** — the login-profile table (`profile1`, `profile2`, `http_exec`,
`http_exec2`) each with its connection method and command steps, so it is
clear the fleet is not all one vendor or one access method.

**Diagnostics** — the same data as Dashboard cut a different way: switches
with active port errors, link flaps, or backups older than 18 days, as its own
worklist rather than buried in per-card badges.

**Topology** — an SVG graph, core switches on the left, one column per zone,
lines back to the core. Not a force-directed layout — the real fleet's
topology *is* hub-and-spoke through the core, so the graph should look like
that.

**MAC Lookup** — the part worth explaining. Asking one switch "where is this
MAC?" is not enough: the address shows up on the uplink port of every switch
between you and the device. The demo walks the chain the way the tool does —
core, then follow CDP to the next hop, then again — until it reaches a port
with no CDP neighbour, which is the real access port.

**Backup** — per-switch config backup age and stale/ok status, grouped by
zone. The real tool overwrites the backup file each run rather than keeping
history — deliberately: config backup here exists to answer "what was running
before the last change," not to be a version control system.

**AP / WLC** — two wireless controllers with their joined access points,
uplink switch, and connection state — the CDP-driven join the real tool
performs between switch ports and WLC-managed APs.

**WR Run** — the nightly write-memory job, per-switch pass/fail with timings,
including a failure so the error path is visible, not just the happy path.

## About the real tool

Flask + React 19 in a single container, talking to devices over Netmiko
(telnet/SSH) and HTTP exec.

Two design decisions carry most of its weight. Fleet state is computed exactly
once, in one place, and every endpoint is a thin projection of that snapshot —
this came out of a real bug where the main dashboard was wrong on 7 of its 10
fields because three code paths each derived "the fleet" their own way. And
the JSON key set of every fleet endpoint is pinned by a contract test, so that
class of drift cannot recur silently. Both are written up as ADRs in the
private repo's `docs/adr/`.

Happy to walk through the private repository on request.
