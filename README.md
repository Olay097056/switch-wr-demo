*English · [ภาษาไทย](README.th.md)*

# switch-wr — public demo

### ▶ [Open the demo](https://olay097056.github.io/switch-wr-demo/)

A walkthrough of an internal tool that manages a 74-switch Cisco campus fleet —
nightly `write memory`, config backup with diff, MAC-to-port lookup, and a CDP
topology graph.

**Everything here is synthetic.** The tool itself manages production network
equipment for a company, so its source stays private and its data never leaves
the building. The fleet shown in this demo was generated: hostnames, management
IPs and the zone layout are invented, drawn from a range the real fleet does not
use. What is faithful is the *shape* — 74 switches across 10 zones with the same
profile and connection mix — so the interface behaves the way it does in
production.

Every sidebar tab opens its own view with live-rendered synthetic data:
**Dashboard** (fleet cards + health ring), **Switches**, **Profiles**,
**Diagnostics**, **Topology** (zone-clustered graph), **Backup**, **MAC Lookup**
(animated CDP walk) and **AP / WLC**.

## What the demo covers

**Dashboard** — fleet health, per-zone switch cards with port usage, backup age,
error and flap counts, and the filters used day to day (healthy / warnings /
critical / stale backup).

**MAC Lookup** — the part worth explaining. Asking one switch "where is this
MAC?" is not enough: the address shows up on the uplink port of every switch
between you and the device. The demo walks the chain the way the tool does —
core, then follow CDP to the next hop, then again — until it reaches a port with
no CDP neighbour, which is the real access port.

**WR Run** — the nightly write-memory job, per-switch pass/fail with timings,
including a failure so the error path is visible.

## About the real tool

Flask + React 19 in a single container, talking to devices over Netmiko
(telnet/SSH) and HTTP exec.

Two design decisions carry most of its weight. Fleet state is computed exactly
once, in one place, and every endpoint is a thin projection of that snapshot —
this came out of a real bug where the main view was wrong on 7 of its 10 fields
because three code paths each derived "the fleet" their own way. And the JSON
key set of every fleet endpoint is pinned by a contract test, so that class of
drift cannot recur silently.

Happy to walk through the private repository on request.
