# Site Build Provider Implementation Plan

## Goal

Replace the current `siteBuilder()` implementation with a first-class provider-backed build resource, removing resource creation from `.apply()` calls and making site builds compatible with Pulumi `--target` and `--exclude` lifecycle behavior.

This is the durable fix for issues where targeted or excluded deploys still evaluate site components that assume build outputs exist.

## Background

Today, `platform/src/components/aws/helpers/site-builder.ts` creates `command:local:Command` inside `output(args).apply(...)`. This violates Pulumi's guidance against creating resources inside `apply()` and makes targeting/excluding unreliable:

- Pulumi still runs the full program to compute the desired graph.
- `--target` / `--exclude` can prevent the builder resource from running.
- Later site code still assumes the build command ran and the output directory exists.

The durable fix is to model site builds as a proper dynamic resource that Pulumi can track directly.

## Feature Flag

Gate the new behavior behind an environment variable while it is introduced:

```sh
SST_SITE_BUILD_PROVIDER=1
```

Rules:

- Default behavior stays unchanged until the new provider is proven.
- When `SST_SITE_BUILD_PROVIDER=1`, migrated components use the provider-backed builder.
- Keep the flag internal and undocumented at first.
- Make the flag easy to remove once the provider path is stable.

## Desired Architecture

Add a new internal dynamic resource, tentatively named `SiteBuild`.

Suggested TS location:

```txt
platform/src/components/build/site-build.ts
```

Suggested RPC provider name:

```txt
Resource.Build.Site
```

Suggested Go location:

```txt
pkg/server/resource/build-site.go
```

The resource must be created synchronously in component constructors or helper functions, not inside `.apply()`. The TS wrapper should live in the provider-neutral build namespace and use the existing RPC provider bridge:

```ts
new rpc.Provider("Build.Site")
```

The Go side should register the matching RPC name:

```txt
Resource.Build.Site
```

## Resource Inputs

Start with a compact input contract:

```ts
interface SiteBuildInputs {
  command: Input<string>;
  directory: Input<string>;
  environment?: Input<Record<string, Input<string>>>;
  outputPath: Input<string>;
  triggers?: Input<Input<string>[]>;
}
```

Notes:

- `directory` must be absolute by the time the provider executes. The TS wrapper may normalize it, but the Go provider is authoritative and must validate it.
- `outputPath` may be absolute or relative to `directory`.
- The provider must return a normalized absolute `outputPath`.
- Reject empty `command`, `directory`, and `outputPath`.
- `triggers` should preserve current always-build behavior initially by passing `[Date.now().toString()]`.
- Later, this can evolve to content hashes to avoid unnecessary rebuilds.

## Resource Outputs

Initial outputs:

```ts
interface SiteBuildOutputs {
  outputPath: string;
  directory: string;
  command: string;
}
```

Notes:

- `outputPath` is the path downstream components consume.
- Do not return `artifactHash` in v1. `SiteBuild` is a build gate, not an artifact indexer.
- Do not return file manifests in v1. Existing uploaders continue to own file enumeration, cache headers, per-file hashes, KV route entries, and invalidation versions.

## Provider Lifecycle

### Diff

Return changes when:

- `command` changes.
- `directory` changes.
- `environment` changes.
- `outputPath` changes.
- `triggers` changes.

Compare every declared input deeply. `triggers` is an extra invalidation channel, not the whole diff contract. Any meaningful input change should trigger an update, not replacement, unless Pulumi dynamic provider semantics require replacement.

### Create

Run the build command in `directory` with the provided environment.

Then validate that `outputPath` exists.

Return:

- opaque stable ID, generated once and stored in state
- outputs including resolved absolute `outputPath`

Do not derive the ID from `directory` or `outputPath`. Input changes belong in `Diff` and `Update`, not in resource identity.

### Update

Run the build command again.

Validate `outputPath`.

Return updated outputs.

### Read

Return prior state without rerunning the build.

Do not validate the output path on `Read`. Do not fail refresh solely because local output artifacts are missing. `Read` is state hydration only; `Create` and `Update` are the only lifecycle methods that validate local artifacts.

### Delete

No-op.

Do not delete user build output directories; current behavior does not clean them.

## Command Execution Details

Implement command execution in Go, using the same process conventions as SST uses elsewhere.

Requirements:

- Preserve stdout/stderr enough for user-facing build logs.
- Include command, directory, and exit code in errors.
- Support long-running builds without timeout.
- Respect environment variables exactly as passed from the platform code.
- Execute through `sh -c <command>` in the configured directory.
- Start from `os.Environ()` and apply explicit environment overrides.
- Publish build stdout/stderr to the SST bus as the primary user-facing log path.
- Provide structured failure context through Pulumi errors; do not duplicate every log line to Pulumi stdout unless the SST bus path proves insufficient.
- Enforce site build concurrency provider-side.

Current semaphore:

```txt
SST_BUILD_CONCURRENCY_SITE
```

Keep this behavior to avoid parallel site builds overloading machines. Follow the existing `Resource.Run` semaphore pattern, but keep `SiteBuild` command execution direct rather than calling `Resource.Run` through RPC.

Acquire the semaphore only around command execution, and release it with `defer` immediately after the command exits or errors. Do not hold the semaphore while calling other providers or while waiting on Pulumi outputs.

## Migration Phase 1: Add Provider Without Callers

1. Add TS `SiteBuild` dynamic resource.
2. Add Go RPC provider implementation.
3. Register it in `pkg/server/resource/resource.go`.
4. Add focused tests for:
   - create runs command and validates output.
   - update reruns when triggers change.
   - diff compares command, directory, environment, output path, and triggers.
   - read does not fail just because output is missing.
   - delete is no-op.
   - relative `outputPath` resolves against absolute `directory`.
   - invalid empty inputs are rejected.

## MVP: Cloudflare SSR Behind Flag

Migrate `platform/src/components/base/base-ssr-site.ts` first when `SST_SITE_BUILD_PROVIDER=1`. This is the first caller for the provider-backed path.

Current behavior:

- Resolves command inside `.apply()`.
- Creates `siteBuilder()` inside `.apply()`.
- Returns `result.id.apply(() => sitePath)`.

Provider behavior:

- Resolve enough inputs outside `.apply()` to construct `SiteBuild` synchronously.
- If command auto-detection needs filesystem reads, keep those reads synchronous in the helper before creating the resource.
- Create `new SiteBuild(`${name}Builder`, ...)` directly.
- Return the site path or output path as a Pulumi output from the `SiteBuild` resource.
- Thread explicit build-selection state into framework build-plan code so skipped builds do not parse missing framework output.

Expected downstream compatibility:

- `cloudflare.SsrSite` can still pass an `Output<string>` into framework `buildPlan()`.
- `ReactRouter`, `Astro`, `TanStackStart`, and SolidStart build-plan methods should need little or no change.
- Any build-plan method that reads local files must short-circuit when build selection is `skip`.

Validation:

- `SST_SITE_BUILD_PROVIDER=1 bun run typecheck:platform`
- `SST_SITE_BUILD_PROVIDER=1 bun run build:platform`
- Add a minimal example under `examples/` for manual validation, following the existing maintainer pattern for examples.
- Manual validation should remove the site output directory before target/exclude checks.
- General reproduction from the example:
  - normal deploy still builds Web.
  - `deploy --exclude Web` does not require Web artifacts when Web is excluded.
  - `deploy --target SomeOtherResource` does not require Web artifacts when Web is not targeted.
  - `deploy --target Web` still builds and validates Web.
- For unrelated target/exclude runs, validation uses:
  - command succeeds.
  - build output directory is still absent afterward.
  - logs do not show the site build command running.
- For normal or directly targeted site deploys, validation uses:
  - command succeeds.
  - expected build output directory exists afterward.
  - logs show the site build command running.

## Next Phase: StaticSite Behind Flag

Migrate `platform/src/components/base/base-static-site.ts`.

Current behavior:

- StaticSite `buildApp()` creates `siteBuilder()` then validates `build.output`.

Provider behavior:

- Create `SiteBuild` directly.
- Move output path validation into the provider.
- Return provider `outputPath`.

Risk:

- Static sites often feed file upload manifests and hashing. Confirm every downstream consumer still receives a path that exists after create/update.
- Do not move manifest generation into `SiteBuild` as part of this phase unless the upload-planning responsibility is redesigned as a whole.

Validation:

- Reproduce issue 5529 with an unrelated `StaticSite` missing output and `deploy --target MyFunction`.
- Normal StaticSite deploy still builds, uploads, and invalidates as before.

## Final Phase: Remove Old Builder

After Cloudflare SSR and StaticSite paths are stable:

1. Remove `siteBuilder()` or leave it only as a compatibility wrapper that delegates to `SiteBuild`.
2. Remove resource creation inside `.apply()`.
3. Remove `SST_SITE_BUILD_PROVIDER` after enough release soak time.

## Interaction With `--target` and `--exclude`

The durable provider fix should reduce reliance on manual skip logic, but targeted/excluded runs still need careful behavior:

- Pulumi will still run the full program.
- Pulumi may not run create/update for non-targeted or excluded `SiteBuild` resources.
- Downstream component code must not assume local artifacts exist when the build resource is not in the effective update set.

Therefore, add a shared platform-level build-selection helper as part of the MVP. Do not use ad hoc name-only checks inside each site component.

```ts
type BuildSelection = "build" | "skip";

function getBuildSelection(metadata: BuildSelectionMetadata): BuildSelection;
```

The helper must understand both component identity and Pulumi selector shapes. It should use the same normalized selector data the CLI uses to translate target/exclude into Pulumi arguments, instead of inventing a parallel interpretation.

Each caller should pass explicit metadata:

- component logical name
- component type or URN identity when available
- artifact-consuming child resource identities or aliases

A component is skipped only when the helper can prove the selected target/exclude makes the site artifact irrelevant:

- Excluded component or excluded artifact-consuming descendants: skip.
- Target selectors present, and none match the component or artifact-consuming descendants: skip.
- Targeting the component itself or an artifact-consuming descendant: build.
- Ambiguous selector matches: build.

When build selection is `skip`:

- Do not create `SiteBuild`.
- Provide inert/stable artifact paths for graph construction.
- Do not parse framework output or enumerate local files under those paths.
- Preserve normal build validation when the component is directly targeted or no target/exclude applies.

This helper can potentially be removed later if component build outputs become entirely provider-owned and downstream code no longer reads local artifacts during program evaluation.

## Resolved Design Decisions

- `SiteBuild` v1 is a build gate, not an artifact indexer.
- No `artifactHash` or file manifest output in v1.
- `Read` returns prior state and never validates or rebuilds local artifacts.
- `Diff` compares all declared inputs deeply; `triggers` is only one invalidation input.
- Logs go primarily through the SST bus; Pulumi errors include command context.
- Concurrency is enforced in the Go provider with the existing `SST_BUILD_CONCURRENCY_SITE` semantics.
- `directory` is absolute at execution time; `outputPath` may be relative but provider outputs are absolute.
- Resource IDs are opaque and stable, not path-derived.
- `Delete` is a no-op.
- `diff` and `refresh` do not intentionally run site builds to satisfy local file reads.
- Proper resource-aware target/exclude matching is part of the MVP, not a later hardening step.
- Ambiguous target/exclude matches build rather than skip.
- Cloudflare SSR is the first caller; AWS StaticSite follows after provider behavior is proven.

## Expected Outcome

With `SST_SITE_BUILD_PROVIDER=1`, migrated site components no longer create build resources inside `.apply()`. Normal deploys continue to build and validate site output. Targeted and excluded deploys stop failing because unrelated site build artifacts are absent.

Once stable, this becomes the default and the environment flag can be removed.
