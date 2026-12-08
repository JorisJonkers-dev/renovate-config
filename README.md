# renovate-config

Shared Renovate preset for JorisJonkers-dev repositories.

## What It Is

`renovate-config` provides the default Renovate policy for org repositories:
semantic commits, dependency dashboards, pinned ranges, grouped first-party
updates, deploy-v2 source pin handling, and guardrails for migration-era
coordinates.

## Use

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>JorisJonkers-dev/renovate-config"]
}
```

## Automerge

Every update except a major merges itself once the repository's required checks pass, and
nothing merges past a red or missing check. Where the repository has **Allow auto-merge** enabled,
Renovate turns on GitHub's native auto-merge for the PR (`platformAutomerge`), and it merges as soon
as `Pipeline Complete` goes green. Where it is not enabled, Renovate merges the PR itself on its
next run after the checks pass, which can be a day later given the schedule above.

Majors still wait for approval on the Dependency Dashboard and are merged by a person. A major can
change behaviour that a green pipeline does not cover.

## Release Age And Vulnerability Fixes

A third-party release is proposed only once it is 7 days old (`minimumReleaseAge`). Renovate is
the estate's release-age gate for every ecosystem: the package proxy serves new versions at once,
and Go, Gradle and Maven have no client-side setting of their own.

A vulnerability fix skips that wait. Renovate reads advisories from GitHub and from OSV
(`osvVulnerabilityAlerts`), and opens the fix at once: no 7-day soak, no schedule window, no
dashboard approval. It merges itself once the required checks pass, like any other update that is
not a major; a fix that needs a major opens at once and waits for a person to merge it.

Every repository also sets a 7-day release age in its package manager's own config:
`minimumReleaseAge` in `pnpm-workspace.yaml`, `exclude-newer` in `pyproject.toml`,
`global-min-publish-age` in `.cargo/config.toml`. With `minimumReleaseAgePackageManagerSync`
Renovate reads that value where it can (pnpm, npm, Yarn, Poetry, Cargo) and waits for the larger
of it and `minimumReleaseAge`, and it passes the age to the package manager for the lockfile
update, so transitive dependencies get the same wait.

A package manager's own release-age setting still applies to Renovate's lockfile update. Renovate
passes no release age to the package manager for a vulnerability fix (with the preset's
`minimumReleaseAgePackageManagerSync`), but it cannot lift one the repository sets itself. Each
ecosystem's way out:

- **pnpm**: automatic. The preset sets `toolSettings.pnpmMinimumReleaseAgeExcludeSecurityUpdates`,
  so Renovate adds the fixed version to `minimumReleaseAgeExclude` in `pnpm-workspace.yaml`
  (`vue-i18n@11.4.22` under `# Renovate security update`). By hand, add `<pkg>@<version>` to that
  list, and remove it once the version is 7 days old. This is why the estate's JavaScript
  repositories use pnpm rather than npm.
- **Cargo**: by hand. Cargo has no per-crate exception, and `--precise` alone is refused for a crate
  younger than `global-min-publish-age`. Turn the age off for the one command:
  `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE=0 cargo update -p <crate> --precise <version>`. Cargo's own
  hint, `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`, works as well for that one command; never
  set it in `.cargo/config.toml`, where it turns the age off for every resolve. Raise the
  requirement in `Cargo.toml` to that version too (Renovate's pull request does) and commit it with
  `Cargo.lock`: otherwise a later `cargo update`, lock file maintenance included, applies the age
  again and puts the vulnerable version back. With the requirement raised, a plain `cargo update`
  fails instead until the release is 7 days old.
- **uv**: by hand. Let the package through by name in `pyproject.toml`, with any dependency released
  alongside it (boto3 needs the botocore of the same day), in one inline table under `[tool.uv]`,
  then lock it: `exclude-newer-package = { boto3 = false, botocore = false }` and `uv lock
  --upgrade-package boto3`. A second `exclude-newer-package` line is a TOML error. Remove the entry
  and run `uv lock` again once the release is 7 days old. Do not use `UV_EXCLUDE_NEWER=false`: it
  writes a lock without the 7-day window, which `uv lock --check` rejects and the next `uv lock`
  reverts.
- **Go, Gradle, Maven**: nothing to do; they have no client-side age, so the fix locks at once.

A uv or Cargo fix younger than 7 days therefore opens at once with a failed lockfile update until
someone runs the line above. Renovate's `env` cannot do it instead: it applies to every branch of a
repository, not only to vulnerability fixes.

An update whose registry gives no release timestamp cannot be aged, so it is not held back
(`minimumReleaseAgeBehaviour: timestamp-optional`). Renovate's default holds such an update
forever: container images on ghcr.io, image digests, GitHub Actions and aqua tools sat under
"Pending Status Checks" on the Dependency Dashboard and never became pull requests.

## Submodules And Lockfiles

Renovate's checkout has no submodules by default. In a repository whose Cargo workspace takes crates from submodules
(rauls-trusty-toolbox, under `components/`), `cargo update` then fails with `no matching package named ...`, the PR
arrives with `Cargo.toml` edited and `Cargo.lock` stale, and every `--locked` job fails (rauls-trusty-toolbox#309).

The fix is `cloneSubmodules`, a repo-scoped option (default `false`). It is **not** set in this preset: several
repositories that extend it carry many or private submodules (`workspace` has dozens, `coursework` includes
`ExtraToast/*` repositories), and cloning those on every run is slow and can fail. A repository that needs it sets it
in its own `renovate.json`:

```json
{ "extends": ["github>JorisJonkers-dev/renovate-config"], "cloneSubmodules": true }
```

A repository's own value overrides the preset's, so `"cloneSubmodules": false` there is the opt-out if it is ever set
here. Submodules are cloned recursively with the credentials Renovate has for the host. Private submodules need extra
setup (for example a `hostRules` entry for the host with a token that can read them); without it the clone fails.

## GitHub Packages Is Not Readable By Renovate

First-party artifacts — `@jorisjonkers-dev/*` npm packages and `dev.jorisjonkers`
maven coordinates — publish only to GitHub Packages, and the hosted Renovate app
has no token for it. Two consequences, both observed:

- Every lookup for those packages returns `no-result`, which the dependency
  dashboard reports as a warning on each repository.
- In a pnpm repository the lockfile cannot be regenerated either, because `pnpm`
  cannot resolve the private packages it already contains. Renovate then raises
  a dependency PR with `package.json` edited and `pnpm-lock.yaml` untouched, and
  every install job fails with `ERR_PNPM_OUTDATED_LOCKFILE`. This hit
  `agents-ui#92` and `agents-ui#96`, each of which needed the lockfile
  regenerated by hand before it could merge.

Maven coordinates work around it with custom managers that follow the source
repositories' release tags. npm lookups are disabled outright, because the same
trick would still leave the lockfile stale: a `custom.regex` update to
`package.json` does not run the npm artifact updater. First-party npm bumps are
therefore done by hand when a client is released.

**The fix needs a credential this repository cannot hold.** Mint a PAT with
`read:packages`, encrypt it at <https://app.renovatebot.com/encrypt> for the
`JorisJonkers-dev` organization, and add:

```json
"hostRules": [
  {
    "hostType": "npm",
    "matchHost": "npm.pkg.github.com",
    "encrypted": { "token": "<encrypted-value>" }
  }
]
```

With that in place, drop the two `enabled: false` rules and the maven custom
managers: lookups resolve, lockfiles regenerate, and first-party bumps arrive
like any other dependency.

## Package Proxy

Renovate resolves third-party packages through the estate package proxy,
`https://packages.jorisjonkers.dev`, which caches them and serves every release at once. The
proxy holds nothing back: the 7-day release age is `minimumReleaseAge` here and each
repository's package manager config (see Release Age And Vulnerability Fixes above).

npm and pnpm are the exception: Renovate resolves them from the public registry, as CI does. The
proxy rewrites every tarball URL to itself, so a lockfile Renovate wrote through it carried proxy
URLs, and pnpm refuses a locked tarball URL that differs from the registry's metadata
(`ERR_PNPM_TARBALL_URL_MISMATCH`).

| Manager | Lookups (`registryUrls`) | Credential (`hostRules`) |
| --- | --- | --- |
| Maven / Gradle | `https://packages.jorisjonkers.dev/maven/` | Bearer, `hostType: maven` |
| pip / uv (PyPI) | `https://packages.jorisjonkers.dev/pypi/simple/` | Basic, user `packages`, `hostType: pypi` |
| Cargo | `sparse+https://packages.jorisjonkers.dev/cargo/` | Bearer, `hostType: crate` |
| Gradle distribution (gradle-wrapper) | `distributionUrl` in `gradle-wrapper.properties` | Bearer, `https://packages.jorisjonkers.dev/generic/` |

The npm `.npmrc` is set to the proxy and keeps `@jorisjonkers-dev` on GitHub
Packages, so lockfile resolution uses the proxy. First-party packages stay direct.

Every credential is the Mend organization secret `PACKAGES_PROXY_TOKEN`, referenced
as `{{ secrets.PACKAGES_PROXY_TOKEN }}`. The hosted app reads it from the web UI,
not from this repository.

### Admin action: add the secret

An organization admin on Mend must add the secret once. Without it, every proxy
request gets 401 and the proxy lookups fail.

1. Open <https://developer.mend.io> and sign in with an account that is an admin of
   the `JorisJonkers-dev` organization.
2. Open the organization's settings page (identified by its "Installed Repositories"
   table) and select **Settings**.
3. Open **Credentials** and select **ADD SECRET**.
4. Name it `PACKAGES_PROXY_TOKEN` and paste the proxy key issued for Renovate. Get
   the key from the packages-system key owner, not from a local file. Do not paste it
   into an issue, PR or chat.

Sources: [Using Secrets with Mend Cloud Apps](https://docs.renovatebot.com/mend-hosted/credentials/),
[Migrating encrypted secrets](https://docs.renovatebot.com/mend-hosted/migrating-secrets/).

### What the hosted app cannot be configured to do

- **Go.** Lookups read `GOPROXY` from the environment
  ([go datasource](https://docs.renovatebot.com/modules/datasource/go/)). That needs
  the `env` option, which is valid only when the deployment's `allowedEnv` lists the
  name ([`env`](https://docs.renovatebot.com/configuration-options/#env),
  [`allowedEnv`](https://docs.renovatebot.com/self-hosted-configuration/#allowedenv)).
  The hosted community app does not document a way for a repository to set it, so
  no `GOPROXY` is configured. Residual risk: `go mod tidy` and Go lookups can see
  versions younger than 7 days from `proxy.golang.org`. `minimumReleaseAge` still
  applies to direct Go updates.
- **Gradle wrapper lockfile updates.** Renovate runs `./gradlew` for lockfile and
  verification updates. The documented hostRules credentials are not passed into
  Gradle, and no Gradle init script is written. The repository's own Gradle
  configuration (the estate's `setup-java-gradle` init script in CI) decides what the
  wrapper resolves. Residual risk: a Gradle lockfile update can resolve from the
  public repositories.
- **uv and Cargo artifacts.** The uv lock is resolved from the indexes declared in the
  repository's `pyproject.toml` (`[[tool.uv.index]]`), and Cargo from the repository's
  `.cargo/config` registries. The preset cannot change those files. Residual risk:
  `uv lock` and `cargo update` can still use the public default index or
  `crates.io` in a repository that does not declare the proxy.

## First-Party Cargo Git Dependencies

A Cargo dependency pinned by git tag to a JorisJonkers-dev repository (for example
`loot-rs = { git = "https://github.com/JorisJonkers-dev/loot-rs", tag = "v0.5.0" }`) updates as soon
as the new tag exists: no minimum release age, no schedule window. Two rules cover it, one by
repository URL and one by crate name, because the Cargo manager reports the crate name as the
dependency name. These updates form their own group, so a third-party crate still in its 7-day
soak does not hold them back, and they merge themselves once the required checks pass.
Third-party crates keep the soak.

## Nix Flake Inputs

The `nix` manager is enabled: every input in a `flake.lock` is tracked by its
git ref, and the inputs that moved arrive together in one PR each Monday. Lock
file maintenance is disabled for `nix`, because it runs a bare
`nix flake update` that ignores package rules. To hold an input back, disable it
in the repository's own `renovate.json` by input name:

```json
"packageRules": [{ "matchManagers": ["nix"], "matchDepNames": ["deploy-rs"], "enabled": false }]
```

## Local Validation

```bash
python3 -m json.tool default.json >/dev/null
npx --yes --package renovate renovate-config-validator default.json renovate.json
```

## Links

- [Organization profile](https://github.com/JorisJonkers-dev)
- [Security policy](https://github.com/JorisJonkers-dev/.github/security/policy)
- [License](./LICENSE)

Copyright (c) Joris Jonkers. Source available for viewing only; use, copying,
modification, redistribution, deployment, or reuse is not licensed. See
[LICENSE](./LICENSE).
