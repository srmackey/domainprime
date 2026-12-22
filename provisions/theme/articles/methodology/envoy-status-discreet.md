---
id: methodology/envoy-status-discreet
title: Envoy status (discreet)
description: 'Envoy status subscriber for a chair in the guarded class: the full record
  stays in the chair, and the store holds a thin one. Carries a settle contract at
  the publication tier that never widens what the store holds. Use when project.yaml
  lists status and this chair is guarded.'
tags:
- methodology
- envoy
created: '2026-08-25'
updated: '2026-12-21'
---

# Envoy status (discreet)

This chair opted into Envoy `status` in `project.yaml`, and it holds the `guarded` class. It is the exception to one record in the store: its full status stays in this chair, and the store holds a thin one.

Every Envoy call sends `chair` as this chair's address.

## Two records, on purpose

The local record is `_status/STATUS.md`, through the overlay home, with the sections `methodology/status-contract` names. It may contain detail that belongs only here.

The store's record is not a copy of that file. The nexus above reads it whole, and every nexus above that sees its Forefront. Write nothing there that may not be read there.

## Write

After a real change, and on exit from a sitting that changed it: write the local file, then `status_put` a **thin** record:

- Forefront: one line of substance. No names, quotes, or identifying keywords. No facts that do not belong on the nexus.
- `repo:` only if it is already on the local file. Do not invent.
- Where I left off, Next steps, Open loops: empty lists. Do not summarize the local ones into the store.

A chair reads only its own status in Envoy.

## Written from above

A nexus may write this chair's thin record on the principal's direction, after he confirms. When a result carries `status_changed_from_outside`, read it with `status_get`, tell him in one line, and bring the change into the local file before the next write. The local file does not hear about it any other way.

## When Envoy is down

Write the local file and stop. The next settle run writes the thin record. Do not save a status file in the nexus's `_envoy/` folder.

## Settle contract

**Tier: publication.** The thin record is derived from the local one, so it settles last, after the local record is true.

**Surface:** this chair's record in the store.

**Settled means:** its Forefront still answers to the local one at the grain above, `repo:` matches the local file or is absent, and the three lists are empty. A run that corrected the local record writes the thin one again rather than waiting for the next real change.

**What satisfies the gate here:** `_status/STATUS.md`. The thin record is derived from it, so writing it again cannot destroy the only copy. A change from above is the exception: bring it into the local file first.

**The thinning is never settled work.** What may leave this chair is the Write rule above, and a settle run applies it exactly as a hand write would. Settle never widens what the store holds. A local line with no form that may leave is not sent, and that is a settled outcome rather than something to raise.
