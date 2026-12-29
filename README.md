# renovate-config

Shared [Renovate](https://docs.renovatebot.com) preset for all Optidigi and shimmy-aga repositories.

Use it in a repo with `renovate.json`:

```json
{ "extends": ["github>Optidigi/renovate-config"] }
```

What it does:

- Eligible dependency PRs merge automatically after required checks pass, subject to repository rules.
- New releases wait 3 days before Renovate proposes them. Major updates wait 14 days. Security fixes have no release-age wait.
- A repository's own rule wins for security fixes too: one that disables a package or sets `automerge: false` keeps that. The fix still opens right away unless the rule disables the package or its `allowedVersions` excludes the fixed version.
- npm and pnpm enforce those 3 days for a lockfile refresh. It has no release date of its own, so without this it would wait forever.
- Coupled packages update together in one PR, majors and security fixes included: `astro` + `@astrojs/*`, and `vite` + `vitest` + `@vitest/*` + `@vitejs/*`.
- Renovate itself writes `package-lock.json` with npm 11. npm 12 refuses some bundled packages, such as Tailwind's, when it only updates the lockfile ([npm/cli#9819](https://github.com/npm/cli/pull/9819) fixes it). Remove `constraints.npm` once an npm 12 release contains that fix. CI and installs are not affected. It also wins over an npm version a repository pins itself.
- Database major versions (Postgres, MySQL) are never bumped automatically.
- Payload updates wait for a person to merge them, because they may need a database migration; its internal and canary builds are skipped. GraphQL stays on 16, the version Payload supports.
- Routine updates and lockfile maintenance are scheduled from 00:00 to 07:00 Amsterdam time by default. Security fixes can open at any time.

## From dependency PR to deployment

```
Renovate PR → CI passes → merges by itself → release moves :stable → infra pins the new image → production
```

- **App repositories:** some apps release after every merge to `main`. Others release Renovate-only changes on weekdays and wait for a person as soon as anything else was merged, or when an update can change a database. The exact rules are in each app's `release.yml`. A release never rebuilds: it points `:stable` at the image CI already tested.
- **Production** follows `:stable` by image digest. There is no staging and no separate approval after a release.
- **Third-party images** (databases, proxies) are pinned in the infra repository. Renovate updates them there with PRs that merge at night once CI passes.
