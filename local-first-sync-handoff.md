# Local-first sync: moved

This file was an early copy of the design notes for syncing a local-first app through a private git repository.
It went stale, so it is now only a pointer. Read these instead:

- **Wire format and protocol:** `SPEC.md` and `test-vectors/` in the `local-first-repo-sync` package repository
  (`~/develop/local-first-repo-sync`, GitHub `mattscilipoti/local-first-repo-sync`). Where anything disagrees with
  it about the format, it wins.
- **Design notes** (data-model lessons, security model, recovery plan, and §17, the review that overrides
  §15-§16): `docs/local-first-sync-handoff.md` in the Squirrel Tracks repository
  (`~/develop/clients/GreatEnough/squirrel_tracks`, GitHub `mattscilipoti/squirrel-tracks`).

For this kit, the remaining work is the sync skill in `shared/skills/`; it should point at those two places and not
copy them. The earlier copy is in this repo's git history (`git log -- local-first-sync-handoff.md`).
