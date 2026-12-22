# Changelog

## [Unreleased]

## [0.2.0] - 2026-12-21

### Changed

- A chair's status is one record in Envoy's store. The local `_status/STATUS.md` and the publish step are gone, except on a guarded chair, or one whose constitution keeps its Envoy status thin, which keeps its full record in its own folder and a thin one in the store.
- `methodology/nexus-pack` replaces `methodology/nexus-board`. The pack is chair status, the agenda, and mail, in one read. The weekly review and the `weekly-pack` skill run from the agenda: overdue, coming up, and the order of the tasks.
- A new install clones Envoy v0.8.0, which these articles need.
- The empty registry no longer has an Always-on column. An existing registry can keep it; nothing reads it.
- A spec that spans chairs hands a slice to a chair by writing one line in its Forefront.

### Removed

- The ranked board, `FOCUS.md`, and `methodology/board-subscriber`.

## [0.1.4] - 2026-12-06

### Changed

- A new install clones Insitu v0.31.2 and Envoy v0.7.1.
- Brain Forge is pinned at v0.2.12. An update that already has the library recopies that framework.

## [0.1.3] - 2026-12-02

### Added

- A new chair's row answers yes or no on sensitivity. It is asked, never defaulted or taken from the parent, and a blank cell is an error `validate` reports.
- Tree setup says how materialize keeps ancestor rules out of a chair with its own protocol, and that a host reading the protocol as a folder of rule files shares its budget with the chair's `AGENTS.md`.

### Changed

- A settle pass runs children before the nexus that holds them, and the chair that ran it settles last, so mail a child leaves for its parent is seen in the same pass.
- The status offer and the desk count stand on their own line after the answer, never in the same sentence as the work.
- The guarded chair's sitrep carries a ranked board line's exact text when the local record covers it, so the board can match it.

## [0.1.2] - 2026-11-02

### Added

- A board line can end with `· waiting` when the principal is waiting on it. Envoy reads it as awaiting rather than unaccounted, so it is never flagged, and it stays until the principal changes it. A rewrite of the board keeps the mark.

## [0.1.1] - 2026-10-31

### Changed

- The session-start pack no longer marks a sitrep stale for its age, or for a date written inside a Forefront. Board lines that are overdue or due within seven days are still called out. A settle-wait heading is the chair's address.
