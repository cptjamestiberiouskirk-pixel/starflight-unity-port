## Summary

<!-- Describe what changed and why. Reference any related issue (for example, Closes #123). -->

## Checklist

- [ ] One focused change on its own branch from `master`, using a conventional commit title (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `ci:`)
- [ ] Added an entry under `## [Unreleased]` in `CHANGELOG.md` (and updated `README.md` if adding a player-visible feature)
- [ ] Matches the style of edited files, uses explicit `!= null` checks on `UnityEngine.Object`, and keeps defensive guards on bounds, division, and loops
- [ ] Preserves original 1986 *Starflight* data and documented rules (no unapproved draft-only or custom balance changes)
- [ ] Contains no em dashes in code, comments, documentation, or PR notes, and no story spoilers in public notes
- [ ] Headless Unity compile check passes (`& "DevTools\HeadlessProbe\compile-check.ps1"` or CI `Compile check`)
- [ ] For gameplay fixes: includes or updates a `DevTools/HeadlessProbe/` scenario verified to fail before the fix and pass after
