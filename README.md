# renovate-config

Shared [Renovate](https://docs.renovatebot.com) preset for all Optidigi and shimmy-aga repositories.

Use it in a repo with `renovate.json`:

```json
{ "extends": ["github>Optidigi/renovate-config"] }
```

What it does:

- Updates merge automatically once CI passes. Nobody merges by hand, except where a repository's own rule says so.
- New releases wait 3 days before Renovate proposes them; security fixes go through right away.
- A repository's own rule wins for security fixes too: one that disables a package or sets `automerge: false` keeps that. The fix still opens right away unless the rule disables the package or its `allowedVersions` excludes the fixed version.
- npm and pnpm enforce those 3 days for a lockfile refresh. It has no release date of its own, so without this it would wait forever.
- Coupled packages update together in one PR, majors and security fixes included: `astro` + `@astrojs/*`, and `vite` + `vitest` + `@vitest/*` + `@vitejs/*`.
- Renovate itself writes `package-lock.json` with npm 11. npm 12 refuses some bundled packages, such as Tailwind's, when it only updates the lockfile ([npm/cli#9819](https://github.com/npm/cli/pull/9819) fixes it). Remove `constraints.npm` once an npm 12 release contains that fix. CI and installs are not affected. It also wins over an npm version a repository pins itself.
- Database major versions (Postgres, MySQL) are never bumped automatically.
- Our own app images are not touched here. They move through their release pipelines and the release workflow (`release.yml` moves `:stable`).
- Runs nightly (00:00 to 07:00 Amsterdam). Security fixes open at any time. The lockfile is refreshed nightly too, unless a repository sets its own schedule.
