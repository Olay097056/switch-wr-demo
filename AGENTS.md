# AGENTS.md

Conventions for any AI agent working in this repository.

## What this repo is — and is not

This is the **public demo** of `switch-wr-tool`, which is private and manages a
company's production network equipment.

**Nothing from the private repository may be copied here.** Not source files,
not test fixtures, not configuration, not comments. If a fact from the real
system would help this demo, restate it in general terms — "74 switches across
10 zones" is fine; a hostname, a management IP, a VLAN ID, a WLC name or a
company prefix is not.

**Never add real data.** Everything in `fleet.json` is generated. Hostnames are
invented and management IPs come from 10.10.x.x, a range the real fleet does not
use. If you regenerate it, keep both properties.

Before committing, check that the diff contains no real identifiers:

```bash
git diff --cached | grep -InE '192\.168|BIT-|M_SWCOR|SRV_SW|belton|GLPI'
```

## Git

- **Never `git push` unless the human explicitly asks for it in that message.**
- **Never `git add -A` / `git add .` blindly.** Stage named paths.
- Commit author identity comes from global git config (`NW <olay097056@gmail.com>`).
- Do not rewrite history that already exists on `origin/main`.

## The demo itself

- Single `index.html` plus `fleet.json`. No framework, no build step — it is
  served straight off GitHub Pages.
- **The honesty ribbon at the top stays.** A viewer must be able to tell within
  one screen that the data is synthetic. Do not remove it, shrink it into a
  footnote, or soften the wording.
- Status values are derived deterministically from each switch name, so the page
  looks identical on every visit. Keep it that way — random values would imply
  live measurement.
- Keep the layout matching the real tool's interface (sidebar, stat tiles,
  fleet-health ring, filter chips, switch cards). The point of this demo is to
  show what the tool actually looks like.

## Docs

- `README.md` and `README.th.md` are kept in sync. Updating one means updating
  the other.
