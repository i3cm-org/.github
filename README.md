# i3cm-org shared workflows

Reusable GitHub Actions workflows for the repositories of i3cm-org.

| Workflow | Trigger in the caller | Does |
|---|---|---|
| `.github/workflows/push.yml` | every push (and PRs on public repositories) | lint, typecat, clippy, build, test; on a tag it also produces the release artifacts |
| `.github/workflows/release.yml` | tags `v*`, after `push.yml` in the same run | checks the artifacts' checksums, signs and publishes them, never rebuilds |

Templates for the calling workflow (copy to `.github/workflows/ci.yml` and adjust):

- `templates/caller-rust.yml`: a Rust workspace (kernel, i3cm-start, drones)
- `templates/caller-module.yml`: a module repository (`i3cm/` and the WASM component in `ops/`)

## Runners

- Branch pushes of private repositories build on the self-hosted runners with the label
  `rustcompile`.
- Public repositories always build on `ubuntu-latest`. This holds if the input `public` is `true`,
  and also if the repository itself is public: the self-hosted runners are never targeted from a
  public repository.
- Pull requests from forks and runs started by bots (`github.actor` ending in `[bot]`) build on
  `ubuntu-latest`.
- **Tag builds**, which produce what gets signed, run on `ubuntu-latest` by default
  (`tag-runner: github`). This keeps a compromised self-hosted host from getting its binaries
  signed. `tag-runner: rustcompile` is an explicit opt-in that accepts this risk; such tag builds
  use empty target, cargo and rustup directories.
- All release jobs run on `ubuntu-latest`.

## What each kind runs

| Step | `rust-workspace` | `module` | `image` |
|---|---|---|---|
| lint | `cargo fmt --all --check`, then `lint-command` | `cargo fmt --all --check` in `ops/`, then `lint-command` | `lint-command` |
| typecat | `typecat-command` (default: typecat's tests, then `catalog.json`) | `typecat check` against `kernel-repository`@`kernel-ref`, with `module-deps` and `module-dirs`, `--server none` | – |
| clippy | `cargo clippy --locked <clippy-args>` | same, in `ops/` | – |
| build | `cargo build --locked --workspace` | `cargo build --locked --release --target wasm32-wasip2`, local paths remapped | – |
| test | `cargo test --locked --workspace` | same, in `ops/` | – |
| pack | – | unsigned package from `pack.mjs` (every run with `kernel-check`, else tags only) | – |
| kernel check | – | `kernel-check` (default on): `i3cm-server module check` in `kernel-image`:v`<version>` on the package and the required modules, see below | – |
| tag: artifact | `dist-command` output in `dist/` | the package | – |
| tag: image | if `image-name` is set: OCI archive from `docker buildx` | – | same |

Typecat, the kernel check and lint can be switched off (`typecat`, `kernel-check`, `lint`, `fmt`,
`clippy`), and the build and test commands can be overridden (`build-command`, `test-command`). See the `inputs` in `push.yml`.

## Kernel check of modules

A module package that the kernel would refuse must not pass CI. With `kernel-check` (default
on), `push.yml` packs the module on every run and runs `i3cm-server module check` (kernel 0.12.8
and later) in the kernel image, without a database or network. The check gets the package and the
required modules: packages from `module-deps` as they are, directories from `module-dirs` as their
catalog parts. The kernel image adds its own catalog and bundled modules. The check then does what
the kernel does at its start and at an installation, without a database:

- the checks of each package and each module part;
- the merge with the kernel's catalog, where a module the start would leave out fails the check;
- the model and the translations;
- the code of the package and of the packages from `module-deps`, compiled and linked against the
  kernel's interfaces, and the named filters bound to hooks. Modules from `module-dirs` join as
  catalog parts; their code is not checked.

Not covered: signatures and trust, the schema changes in the database, and the module sync per
tenant.

`kernel-check-versions` names the kernel versions to check against, one per line. By default it
is the module's `minKernel` from the package's `module.json`, compared as SemVer, and at least
0.12.8 (so `0.12.8-rc.1` or an older `minKernel` checks against 0.12.8). A list given replaces this
default. The image `kernel-image:v<version>` must be pullable without credentials; a missing image
fails the job. The workflow has no `packages: read` permission, so the kernel's image package must
be public. The runner needs Docker.

Each version's report is printed; its errors become annotations (with the file, where the report
names one), and the job summary gets one line per kernel version. An error in any version, or a
refused call (exit status 2), fails the job.

## Artifact handoff

On a tag, `push.yml` uploads `i3cm-package-<attempt>`, `i3cm-dist-<attempt>` or
`i3cm-image-<image name>-<attempt>` with a `SHA256SUMS` file. It returns the artifact name and the SHA-256 of
that file as outputs. The caller passes these outputs to
`release.yml`. The release jobs download the artifacts from the same run, compare both checksums,
and only then sign. Images are pushed from the OCI archive with `skopeo --preserve-digests`, and
the pushed digest must equal the digest the build recorded.

## Binding to repository and tag

`release.yml` refuses to sign anything that does not belong to the calling repository and tag:

- The tag must match `v<major>.<minor>.<patch>[-<pre>]`, and the tagged commit must be on the
  default branch (`git merge-base --is-ancestor`).
- The version is the tag without `v`. The package must be `<package-name>-<version>.tar.gz`, and
  its registry entry and its `module.json` must name the same module.
- `package-name` and the last segment of `image-name` must be on the list of names for the
  repository. That list is kept in `release.yml` (job `gate`), not in the calling repository:
  `i3cm-<name>` publishes the module `<name>` or the image `i3cm-<name>`. The exceptions are
  listed there (for example `i3cm-drones` publishes `i3cm-drone` and `i3cm-runner`, and
  `i3cm-base` publishes `i3cm-kernel` and `i3cm-ui`, and `i3cm-base` as the old name of the
  kernel image).
- The image name in the artifact must equal the input `image-name`.

## Signing and publishing

- **Images:** the job `image-push` pushes the archive to `ghcr.io/i3cm-org/...` with the tag. It
  never moves an existing tag; a re-run with the same digest is accepted. A separate job,
  `image-sign`, never sees the archive. It signs by digest with cosign v2
  (`--key env://I3CM_COSIGN_KEY`, `--tlog-upload=false`) and verifies the signature against the
  repository's `cosign.pub` (input `cosign-public-key`) with cosign v3.1.7 and
  `--rekor-threshold=0` (no transparency log entry required; it replaces the deprecated
  `--insecure-ignore-tlog`). Signing stays on v2, which stores the signature under the tag
  `sha256-<digest>.sig`; v3 still finds it there. cosign needs write access to ghcr to
  store the signature, so `image-sign` holds `packages: write`. The registry login is its own
  step, and the key is only in the environment of the signing step.
- **Image aliases** (input `image-aliases`): further names of the same image, for example the old
  name of a renamed image for one release. `image-push` copies the pushed digest to each alias
  under the same tag (never moving an existing tag), and `image-sign` signs and verifies each
  alias by digest; cosign keeps the signature next to the image, so every name needs its own.
  Each alias must be on the repository's list of names (job `gate`). The release notes name
  every alias with its digest.
- **Pre-releases:** a tag `v<x.y.z>-<pre>` (for example `v1.2.0-rc.1`, a probe before the real
  tag) runs the same path. Images and aliases get only that tag; no floating tag such as `latest`
  exists, so nothing else moves. The GitHub release is marked as a pre-release and never becomes
  the latest release (`--prerelease --latest=false`), also when it existed before the job; a
  module's release `<name>-<version>` in the registry likewise. Stable tags are unchanged. Outside modules, `version-package` accepts a pre-release tag of its Cargo
  version (`v1.2.0-rc.1` for `1.2.0`), so the probe needs no version change; a module's tag must
  equal its version.
- **Several images from one repository:** call `push.yml` and `release.yml` once per image. The
  concurrency groups of `push.yml` include the kind and the image name, so the calls of one run
  do not cancel each other. Let the second release call need the first, so that only one of them
  creates the GitHub release; the second adds its image to the release notes.
- **Module packages:** signed in the format of the kernel's `pack.mjs` (ed25519 over the SHA-256
  of the package, hex, `<package>.sig`) with `I3CM_SIGNING_KEY`. The signature is checked against
  the organisation's public key (input `signing-public-key`). While the key changes, the input
  may name several keys separated by spaces (`"<old> <new>"`); the signature must verify with one
  of them, and the log names which. The list only checks which key signed; whoever verifies a
  package (an instance, a consumer pinning a key) needs the new key before the secret changes. The
  package is attached to the tag's
  release and, with `I3CM_REGISTRY_TOKEN`, uploaded to `i3cm-org/i3cm-registry` as the release
  `<name>-<version>`. A release that already exists there is never replaced.
- **Release files** (`dist-command`, e.g. the kernel's WIT package) are attached to the tag's
  release. With `dist-sign: true` the job `sign-dist` adds a `<file>.sig` for each of them, made
  with the same `I3CM_SIGNING_KEY` and checked against `signing-public-key`; pass the secret on.
  The signature (ed25519, hex) is over a text of five lines, each ended by a line feed:
  `i3cm-dist-v1`, the repository (`i3cm-org/...`), the tag, the file name and the SHA-256 of the
  file in hex. It therefore holds only for this file of this release. It never holds for a module
  package, whose signature is over the bare SHA-256. To verify (OpenSSL 3, in the
  directory of the file, `FILE` its bare name, `PUB` the hex key that is the default of
  `signing-public-key`):

  ```sh
  t=$(mktemp -d)
  printf '%s\n' i3cm-dist-v1 "$REPO" "$TAG" "$FILE" "$(sha256sum < "$FILE" | cut -d' ' -f1)" > "$t/text"
  printf '302a300506032b6570032100%s' "$PUB" | perl -ne 'chomp; print pack "H*", $_' > "$t/pub.der"
  perl -ne 'chomp; print pack "H*", $_' "$FILE.sig" > "$t/sig.bin"
  openssl pkeyutl -verify -pubin -keyform DER -inkey "$t/pub.der" -rawin -in "$t/text" -sigfile "$t/sig.bin"
  ```
- **Signed list:** the job `list-entry` writes the list entries (`entries/modules/...`,
  `entries/images/...`) and opens a pull request in the registry. The registry's own workflow then
  checks and signs them. This job is a placeholder: it is skipped unless `tuf-entry: true` is set
  and `I3CM_REGISTRY_TOKEN` is available.

## Required settings (not changed by these workflows)

Each repository that releases needs:

- An **environment `release`**. Under deployment branches and tags, allow only tags `v*`. Add
  required reviewers as JSP decides. The jobs `sign-package`, `sign-dist`,
  `image-sign`, `publish` and `list-entry` run in it. With required reviewers, each of these jobs waits for approval.
- The signing secrets (`I3CM_SIGNING_KEY`, `I3CM_COSIGN_KEY`, `I3CM_COSIGN_PASSWORD`,
  `I3CM_REGISTRY_TOKEN`) as **environment secrets of `release`**, not as repository or
  organisation secrets. Otherwise anyone with write access could read them from a workflow of
  their own.

Recommended for the organisation:

- A **tag ruleset** for `v*` in all repositories: only JSP and the coordinator may create tags;
  deleting tags and moving them are forbidden.
- A **branch ruleset** for `main` of `i3cm-org/.github`: changes only by JSP. Whoever controls
  that branch controls every CI run and `release.yml`.
- A runner group for `rustcompile` that only selected private repositories may use. Require
  approval for runs from outside collaborators, and disable workflows from fork pull requests in
  private repositories.

## Security rules

- Every action is pinned by its full commit SHA, with the version in a comment.
- Each job has minimal `permissions`. No `pull_request_target`.
- `push.yml` never receives secrets. Secrets go only to `release.yml`, whose jobs run only for tag
  pushes on GitHub-hosted runners. Each secret is passed explicitly, never with `secrets: inherit`,
  and is read only by the step that needs it.
- No secret is printed. Keys are passed as environment variables and are never written to a file.
- Caching on the self-hosted runners: one cargo target directory per runner, repository and
  toolchain under `~/.cache/i3cm-ci/target/`. It is dropped when it grows beyond `target-max-gb`.
  `CARGO_HOME` and `RUSTUP_HOME` are per runner and repository under `~/.cache/i3cm-ci/home/`.
  `RUSTUP_TOOLCHAIN` is set per job, so parallel runs never switch each other's toolchain. On GitHub-hosted runners `rust-cache` is used,
  only the default branch saves the cache, and tag builds restore nothing.
- Inputs are code: commands such as `test-command` run as given. They come from the calling
  workflow file, not from a pull request author.
- Concurrency: a new push to a branch cancels the running checks of that branch. Tag runs are
  never cancelled. Do not add a `concurrency` group with the same name in the caller.

## Prerequisites on the self-hosted runners

`git`, `curl`, `python3`, a C toolchain (`cc`) and, for images built on branch pushes, Docker with
buildx. The workflow installs Rust (via rustup) and Node.js.

## Kernel tools for modules

Module runs read `typecat` and `pack.mjs` from the public kernel repository (`kernel-repository`
at `kernel-ref`) without a token. If that checkout fails, the run stops with an explicit error.

## Pinning

The templates call `@main`. Before a repository sets its first tag, pin its caller to a commit SHA
of this repository.
