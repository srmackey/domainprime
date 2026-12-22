---
id: methodology/status-contract
title: Status contract
description: 'Every active chair keeps one status record in the status store: forefront,
  where we left off, next steps, open loops. Every line is closable by this chair.
  Nexus-usable one-line Forefront. A slice handed to a chair is announced in its Forefront.
  Carries a settle contract at the digest tier.'
tags:
- methodology
- status
created: '2026-08-17'
updated: '2026-12-21'
---

# Status contract

Every active chair carries one status record: the uniform "where am I / what's next" surface. It lives in the status store, and `methodology/envoy-status` is the door. There is no local file beside it. The exception is a thin chair: one that is `guarded`, or whose constitution says its status in Envoy stays thin. Its full record stays in its own `_status/STATUS.md`, and `methodology/envoy-status-discreet` or that constitution says what the store may hold.

| Section | Holds |
|---|---|
| Forefront | The single thing to pick up next |
| Where I left off | 2 to 4 lines of state, absolute dates |
| Next steps | Short ordered list |
| Open loops | Waiting-on items, pending decisions |

- **Status is state, AGENTS.md is doctrine.** Status never accretes in a constitution. Constitutions change rarely and deliberately.
- **Every line is closable by this chair.** Forefront, next steps, and open loops hold work this chair can do and can finish. A step another chair has to take is not a next step here, and a finding about another chair is not an open loop here. It leaves as an export under `methodology/envoy-mail` and comes off these books. A spec this chair holds is the board for that work (`methodology/plan-lifecycle`). Forefront may point at it. Do not recopy its slices here. Side work handed here from another chair's spec arrives as mail and is then this chair's. Sequencing on a spec this chair does not hold is not a line here. A duplicate ledger only ever diverges from its home, and the chair holding the copy is the one that cannot close the line.
- **A slice handed to this chair is one line.** When a spec held at another chair gives this one a slice, the chair holding the spec writes this Forefront: the slice, the spec's path, and its workspace. That pointer is the permission to open that spec, and nothing else in that workspace. `methodology/plan-lifecycle` says what may be updated there.
- **Nexus-usable Forefront.** One line. The real next move. When a date exists, write it as ISO (`2026-08-08`). A date the principal should see coming belongs on the agenda (`methodology/envoy-agenda`), not only here.
- **Desk count.** When `desk/` exists at this chair's root and the count is not zero, add one line after the answer: the count of files there. Skip `README.md` and `_archive/`. Omit the line at zero. The filenames wait until he asks what is on the desk. The count does not replace Forefront, and it is not a reason to print the rest of the status. The line is only the count and, on a first turn, the status offer. It does not share a sentence with the work, and nothing about the session follows it.
- **Refresh:** making this record true is a settle run. `methodology/settle` holds the operation and says when it fires.
- **Exit ritual (mandatory):** before leaving a project after meaningful work, settle. Forefront first. The agent finishing the work is the one who knows what's next.
- **Status routing:** "what's next with X" / "where am I at in Y" is a status read. A chair reads itself, and a nexus reads its direct children. For a chair further down, the child nexus's status carries its Forefront, and the rest takes a step-in. No constitution load is needed for a pure status question. "I want to work on Z": read the Forefront, then run the entry ritual and start there. "Where am I at across everything": on a nexus, the pack in `methodology/nexus-pack`.
- **Written from above.** On the principal's direction, a nexus may write the status of a chair below it. That is a directed edit, not a settle: nothing else on that chair is judged or changed.
- **Status summarizes, it doesn't own.** Projects with richer internal state keep that state. Status is the digest and points inward.
- A chair with no status record gets one on first meaningful touch.
- **Absolute dates only.** Write `2026-08-08`, never "today".
- **A leftover status file.** A `STATUS.md` at a chair's root or under `_status/`, on a chair that is not thin, was written by a session running an older protocol. Do not assume the newer one wins. Bring over what only the file says, then remove it.

## Settle contract

**Tier: digest.** Status summarises sources, so it settles after them. On a thin chair, the copy in the store settles after the local record.

**Surface:** the four sections read together, plus whatever Forefront points at. Reading them one at a time is what lets the same item sit in two of them unnoticed.

**Settled means:** Forefront names the real next move for this chair; nothing in the four sections is landed, stale, or orphaned; no item appears in two of them; and no line belongs to another chair.

**What satisfies the gate here:** a landed paper, a commit, tag, or release, an archived inbox letter and its `_log.md` row, the file the line points at.

**Duplicate precedence.** This surface ranks its own sections, so it declares the ranking rather than leaving it to the orchestrator: a paper beats Forefront, Forefront beats next steps, next steps beat open loops. An item lives in exactly one of them.

**Not this chair's** is the closable rule above, enforced rather than merely stated. A line only another chair can close leaves as an export and comes off these books in the same run.

Reason: the record used to be a local file with a published copy. The publish step was the one that got missed, and a chair above then read an old line. One record, read live, leaves nothing to forget.
