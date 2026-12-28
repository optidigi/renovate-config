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

App CI builds and tests the merged commit, whether it came from Renovate or a developer. Where a scheduled release is configured, eligible Renovate-only changes can be promoted automatically to `:stable`. Feature and mixed changes wait for a manual release. Promotion reuses the tested image digests. `:main` follows successful main builds for apps still using permanent staging. Temporary staging uses an explicitly requested build.

Infra tracks first-party release tags and pins their digests. Separate host approval is the current deployment default. The proposed flow automatically allows routine first-party `:stable` pin changes only after the host independently verifies the exact infra revision, successful CI and current qualification evidence for the complete product image set. Infra code, routing, permissions, vendor updates and risky database migrations still require explicit approval. Renovate handles eligible third-party image updates in infra under its repository rules. See the [infra host approval guide](https://github.com/optidigi/infra/blob/main/docs/host-approval.md).

Before enabling automatic deployment, verify an eligible dependency update from merge SHA through qualification, unchanged digests at promotion, tracker pins and running image versions. Verify that mixed changes wait for a manual release and that missing or stale evidence, incomplete image sets and out-of-scope changes cannot deploy automatically.
