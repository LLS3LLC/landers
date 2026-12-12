# LS3 LLC campaign inventory

`registry.json` lists every LS3 campaign: one entry per product, merchant or network offer.
It is the single place to see what exists, where it lives and what state it is in.

## Adding a campaign
1. Give it the next ID (`CAM-002`, `CAM-003`, ...). IDs are never reused.
2. Create its own directory at the repo root (lowercase, hyphens), so campaigns never share files.
3. Add an entry to `registry.json` with at least: id, name, directory, status, type, merchant,
   destination, category, network, traffic_sources, tracking.utm_campaign.
4. Use the campaign ID in lowercase as `utm_campaign` on every link and QR code.

## Campaign types
- **Affiliate network offer** (FlexOffers, Perform[cb], ...): built with `/launch-offer`. The
  network's offer rules and approval process apply.
- **Distributor / direct sales** (e.g. CAM-001, Neumi): the manufacturer's distributor policies
  apply on top of the ad platforms' rules. Everything waits for the manufacturer's compliance
  approval where its policy requires it.

## Status values
`development` → `ready-for-approval` → `approved` → `active` → `paused` / `retired`.
Only `active` campaigns may receive paid or commercial traffic.
