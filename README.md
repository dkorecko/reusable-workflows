# reusable-workflows

Shared CI/CD pieces for our apps and libraries, across the `dkorecko`, `devitysw` and `compexorg`
accounts. This repository is public so that repositories in any of them can use it.

## Deploys

- `reusable-vps-deploy.yml`: builds an ASP.NET Core app and copies it to the VPS.
  - `deploy_strategy: restart` (default): swaps `current` and kills the process; systemd starts
    it again after 10 s. Every older release is deleted.
  - `deploy_strategy: bluegreen`: no downtime, for apps that Fleet runs blue/green
    (`blueGreen = true` in Fleet's `hosts/vps/dotnet-apps.nix`). The server starts the release
    next to the live one, waits for its `/healthz` (the process and the database), moves traffic,
    and stops the old copy after a 30 s drain; a release that is not healthy never gets traffic,
    and the run fails. The live release and the previous one are kept. `rollback_to: previous` (or a release id from
    `sudo fleet-app <app> status`) goes back without building. Before deploying, it fails on a
    new migration that drops, renames or alters existing schema, which the live release may still
    use; do that in a later release, or mark the migration `// contract: <why it is safe>`.
- `reusable-astro-deploy.yml`: builds an Astro site and deploys it.

## SemVer releases of NuGet packages

Used by `devitysw/Devity` (`Devity.*`, from `2027.0.0`) and `dkorecko/Nexlo` (`Nexlo.Client`,
`Nexlo.Common`, from `1.0.0`).

Both repositories run their release workflow by hand (`workflow_dispatch`, nothing to type in); the
version still comes from the commits, and the run summary shows which commit counted as what.

- `semver-version.yml` works out the next version from the conventional commits since the last
  `vX.Y.Z` tag that touch the given paths: `type!:` or a `BREAKING CHANGE:` footer is a major,
  `feat` a minor, `fix`/`perf`/`refactor`/`revert` (or a subject that isn't a conventional commit) a
  patch; `docs`/`test`/`ci`/`chore`/`build`/`style` alone release nothing. With no tag yet, or a last
  tag below `initial_version`, it releases `initial_version`.
- `semver-release.yml`, called after publishing, creates the tag and a GitHub release listing the
  commits (Renovate shows these notes in its pull requests).

```yaml
permissions:
  contents: write   # tag
  id-token: write   # NuGet trusted publishing
jobs:
  version:
    uses: dkorecko/reusable-workflows/.github/workflows/semver-version.yml@main
    with:
      initial_version: '1.0.0'
      paths: 'MyLib MyLib.Abstractions'
  publish:
    needs: version
    if: needs.version.outputs.release == 'true'
    # ... dotnet pack -p:Version=${{ needs.version.outputs.version }} and push
  tag:
    needs: [version, publish]
    uses: dkorecko/reusable-workflows/.github/workflows/semver-release.yml@main
    with:
      version: ${{ needs.version.outputs.version }}
      previous_tag: ${{ needs.version.outputs.previous_tag }}
      paths: 'MyLib MyLib.Abstractions'
```

## Pull request check (.NET apps)

`reusable-dotnet-pr-check.yml` builds every pull request the way the deploy does: `dotnet restore
--locked-mode`, a Release build (warnings stay warnings), `dotnet test`, and `dotnet ef migrations
has-pending-model-changes` when `ef_project` is set (dotnet-ef at the app's EF Core version). It
builds with the SDK it installs (`dotnet_version`, default `10.0.x`, the same as the `sdk:10.0`
images), not a newer one the runner image may carry: the implicit
`Microsoft.AspNetCore.App.Internal.Assets` entry in `packages.lock.json` follows the SDK.

On a `renovate/*` branch it first restores without the lock (`--force-evaluate`), because Renovate
does not regenerate `packages.lock.json` for a `global.json` change such as a Devity.Sdk update. If a
lock file changed, a second job (which runs no code from the repository) commits only the
`packages.lock.json` files as github-actions[bot], pushes them and starts the caller again by
`workflow_dispatch`, which reports on the new commit. GitHub also lists a `pull_request` run for
that push as "action required": it never runs and adds no check, so ignore it.

```yaml
# .github/workflows/pr-check.yml
name: PR check
on:
  pull_request:
  workflow_dispatch: # the lock-file job starts the check again with it
jobs:
  pr-check:
    uses: dkorecko/reusable-workflows/.github/workflows/reusable-dotnet-pr-check.yml@main
    permissions:
      contents: write # only the job that commits regenerated lock files on Renovate branches
      actions: write # and starts this check again for that commit
    with:
      solution: MyApp.sln
      ef_project: MyApp.Internal          # optional: the project with the DbContext
      ef_startup_project: MyApp.Web       # optional, defaults to ef_project
      # apt_packages: "ffmpeg mkvtoolnix" # what the tests need
      # npm_ci: "."                       # for a build that needs node_modules installed first
      # playwright: true                  # installs Chromium after the build (on ubuntu-24.04)
      # test_filter: "Category!=Slow"
      # env: |                          # placeholder settings the app requires at startup
      #   MYAPP_API_URL=http://localhost
```

## Renovate

[`renovate/default.json`](renovate/default.json) is the shared Renovate preset. Each app has a
`renovate.json` like this:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dkorecko/reusable-workflows//renovate/default"]
}
```

What it does:

- Runs **before 7am on Mondays** (Europe/Bratislava), at most 6 open pull requests and 3 new ones an
  hour. Security fixes come at any time. A dependency dashboard issue lists everything pending; tick
  an entry there to get its pull request now.
- Waits **3 days** after a release before proposing it (except our own `Devity.*` and `Nexlo.*`).
- Groups updates into one pull request each:
  - **Devity and Nexlo packages**: `Devity.*` (incl. `Devity.NETCore.MailKit`) and `Nexlo.*`.
  - **.NET**: `Microsoft.AspNetCore.*`, `Microsoft.Extensions.*`, EF Core and its Npgsql/Pomelo/Microting
    providers, `dotnet-ef`, the SDK in `global.json` and the `mcr.microsoft.com/dotnet/*` images in
    Dockerfiles. Patches within the current .NET go together; a new .NET major is a separate pull
    request that is only created once you tick it on the dashboard (it also needs the target
    framework changed by hand).
  - **test packages** (xUnit, NUnit, bUnit, Playwright, Testcontainers...).
  - **npm build tooling**: every devDependency, plus Tailwind, PostCSS, Babel and esbuild wherever
    they are listed.
  - **Astro** and `@astrojs/*`.
  - **GitHub Actions**.
- Major updates are never automerged and get a `major` label. Database images (MySQL, Postgres,
  Redis...) get no majors at all: those need a data migration.

### Automerge

[`renovate/automerge.json`](renovate/automerge.json) automerges minor, patch and digest updates
(not majors, not 0.x packages) once the pull request's checks pass, on weekdays 8am-3pm. Add it only
to repositories whose pull requests are **built and tested** by a workflow, because merging to the
default branch deploys (for the apps):

```json
"extends": [
  "github>dkorecko/reusable-workflows//renovate/default",
  "github>dkorecko/reusable-workflows//renovate/automerge"
]
```

It uses Renovate's own merge (not GitHub's auto-merge), so a branch with no checks at all is never
merged. Ticky, Devity and the apps that call `reusable-dotnet-pr-check.yml` have pull request CI;
the apps on Devity.Sdk use `renovate/devity` (below) rather than this preset.

### Devity updates

[`renovate/devity.json`](renovate/devity.json), for apps on Devity.Sdk whose pull requests run
`reusable-dotnet-pr-check.yml`. Add it after `renovate/default`:

- Devity (the SDK in `global.json` `msbuild-sdks` and the `Devity.*` packages) gets its own pull
  request, outside the Nexlo group, at any time of the week.
- Minor and patch updates are automerged by Renovate once every check on the head commit passed, on
  weekdays 8am-3pm (merging deploys). Majors stay a pull request to review.
- Not before a release is **4 hours** old. The `Devity.*` prefix is not reserved on nuget.org; every
  `Devity.*` ID the apps use already belongs to our account, so only we can publish new versions of
  them, and the delay leaves time to notice nuget.org's "package published" email for a release we did not
  make and unlist it. Renovate cannot filter updates by package owner.
- `gitIgnoredAuthors` lists github-actions[bot], so the lock-file commit doesn't count as a manual
  edit (Renovate never automerges a branch someone else changed).

Fleet keeps its own `renovate.json` (Nix flake inputs and container images, nothing this preset
covers).
