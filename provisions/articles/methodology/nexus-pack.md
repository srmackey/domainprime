---
id: methodology/nexus-pack
title: Nexus pack
description: 'What a nexus shows when asked where everything stands: chair status,
  the agenda, and mail, in one read. On request, never at session start. Weekly review
  runs from the agenda. Not a node reckoning.'
tags:
- methodology
- nexus
created: '2026-08-18'
updated: '2026-12-21'
---

# Nexus pack

A nexus sees where everything stands through two records, and keeps no list of its own. Chair status says where each chair is. The agenda says what matters and when. The principal's priorities are the order of the agenda's tasks. The agent does not invent priority. This is awareness, not a container of node work.

## Session start

The pack is given when he asks. It does not gate the session. It is not a settle of every node.

On the first turn, if he did not ask, do not call `now_view` and do not print the Forefronts or the inbox count. One sentence offering to check status is the whole readout. When `desk/` exists at this nexus's root and the count is not zero, that sentence leads with the count. It stands after the answer, on its own (`methodology/status-contract`). It does not share a sentence with the work, and nothing about the session follows it. A waiting mail note is still one line, and an empty list is silence. The agenda's line of counts is `methodology/envoy-agenda`, and it prints either way. Naming a task is not an ask.

## The pack

Asking is a request for status, the agenda, or the Forefronts with no chair named, or one of `where am I at across everything`, `what's on the board`, `meta pack`. A named chair stays on `methodology/status-contract`.

Call `now_view` with `chair` as this nexus. It returns its chairs' status, the open agenda rows for this nexus and every chair below it, and open mail. Compose in this order:

1. **Agenda, dated.** Overdue first, then what is due within 7 days. Name the chair a row is for.
2. **Agenda, tasks,** in order. The first is the default next move. If there are none, say so. Do not invent one.
3. **Forefronts,** one line each. Under a child nexus, indent its own chairs the same way. Print `repo:` as the next indented line when present. A chair with no status gets its name and "no status".
4. **Mail.** Open notes are the bell, not a reason to process. Then the count of files in this nexus's `inbox/`, read through the overlay home (skip `_log.md`, `README.md`, `_archive/`).
5. **Desk count,** when `desk/` exists at this nexus's root and it is not zero. Skip `README.md` and `_archive/`. The filenames wait until he asks what is on the desk.

Do not paste Next steps or Open loops. A sensitive chair's line stays as thin as that chair wrote it. Do not flag a status for its age, and do not read a date inside a Forefront as a deadline.

Ask nothing mandatory. Do not step into a node. Do not start the first task unless the principal says to. Do not settle any node from this chair.

If Envoy is down, say so. Do not rebuild the pack by walking the chairs.

## Weekly review

Trigger: `weekly review`, `review the week`, or `update the agenda`.

1. **Overdue.** Each overdue item, one line. He closes it, gives it a new date, or drops it.
2. **Coming up.** What is due through the end of next week.
3. **Tasks, in order.** He reorders, adds, closes, or drops.
4. **Forefronts.** Read them beside the tasks. Where a chair's next move looks like it belongs on the agenda, propose the line once.

Then wait, and write what he says with the agenda tools. Post a line for a chair with `node`, so that chair can close it. Only the root nexus reorders tasks. From another nexus, take his order and carry it to the root as mail. Do not open nodes or settle them unless he names them.

## Work with no chair yet

A life item or an idea with a date goes on the agenda as this nexus's own row until it is done, dropped, or promoted. Do not grow domain notes at a nexus root. When a cluster is clearly a domain, propose a node under the nexus it belongs to and wait.

When the registry changes (new sibling, disposition, inbox added), `map_upsert` in that same sitting.

**Class: composition, dependent.** Names Envoy's pack and agenda. The vault does not enforce that declaration.

Reason: a ranked list kept above the chairs went stale each time a chair moved, and matching its wording to the chairs' own never worked well. Status read live and an agenda any chair can post to hold everything that list held.
