# WIM Addon Development Guidelines

## Version Updates

When updating the addon version:

1. Update version in **two places**:
   - `WIM.toc` - the `## Version:` field
   - `WIM.lua` - the `WIM_VERSION` variable

2. Update changelog in `Locales/Changelog/` for all locale files present in that folder. Write changelog entries for end users, not developers — avoid internal details like variable names, function names, or implementation specifics.
3. Consider updating `README.md` if the changes are significant (new features, new contributors, etc.).

## Git policy

Personal-use fork — no upstream pull requests. Never run `git commit`, `git push`,
`git pull`, `git merge`, or `git rebase`; only read-only commands (`git diff`,
`git status`, `git log`, `git show`). Upstream sync is handled by the CI
`rothiss-sync.yml` (rebase + Discord alert on conflict); leave committing/pushing
to the maintainer.

