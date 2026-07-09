# tree-sitter-cli-builder

Builds `tree-sitter-cli` from source as a **statically linked musl binary**,
so it has no dynamic GLIBC dependency at all. This avoids the problem where
the official prebuilt Linux binaries from
[tree-sitter/tree-sitter](https://github.com/tree-sitter/tree-sitter) are
linked against GLIBC 2.35/2.39, which is newer than what RHEL 9 (GLIBC 2.34)
ships.

Because the resulting binary is fully static (no libc dynamic linking at
all), it will run on RHEL 9 as well as effectively any other x86_64 Linux
system, regardless of GLIBC version.

## How it works

`.github/workflows/build.yml`:

1. Resolves the tag to build (latest `tree-sitter/tree-sitter` release by
   default, or a specific tag via workflow input).
2. Checks out that tag from `tree-sitter/tree-sitter`.
3. Builds the `tree-sitter` CLI binary with
   `cargo build --release --target x86_64-unknown-linux-musl`.
4. Verifies the binary is statically linked (`ldd` should report "not a
   dynamic executable").
5. Packages it as a `.tar.gz` + `.sha256` checksum.
6. Uploads it both as a workflow artifact and as a GitHub Release asset
   tagged with the same tree-sitter version.

## Usage

### 1. Trigger a build

From the GitHub Actions UI: go to **Actions → Build tree-sitter-cli (musl
static, glibc-independent) → Run workflow**. Leave the `tag` input blank to
build the latest release, or supply a specific tag (e.g. `v0.24.7`).

Or, once you have `gh` installed/authenticated somewhere with GitHub access:

```sh
gh workflow run build.yml
# or a specific tag:
gh workflow run build.yml -f tag=v0.24.7
```

### 2. Download the artifact

Once the run finishes, grab the release asset from a machine that *does*
have GitHub access:

```sh
gh release download <tag> --repo <you>/tree-sitter-cli-builder \
  -p 'tree-sitter-cli-*-linux-x64-musl.tar.gz*'
```

(or download it manually from the repo's Releases page in a browser).

Verify the checksum:

```sh
sha256sum -c tree-sitter-cli-*-linux-x64-musl.tar.gz.sha256
```

### 3. Transfer to the airgapped box

```sh
scp tree-sitter-cli-*-linux-x64-musl.tar.gz user@airgapped-host:/tmp/
```

### 4. Install on the airgapped RHEL 9 box

```sh
tar -xzf /tmp/tree-sitter-cli-*-linux-x64-musl.tar.gz -C /tmp
sudo install -m 0755 /tmp/tree-sitter /usr/local/bin/tree-sitter

# sanity check — should show "statically linked" / "not a dynamic executable"
file /usr/local/bin/tree-sitter
ldd /usr/local/bin/tree-sitter

tree-sitter --version
```

## Notes

- Only `x86_64` is built. If you need `aarch64`, add a matrix leg to the
  workflow using target `aarch64-unknown-linux-musl` (needs a cross linker,
  e.g. via the `cross` tool or an aarch64 musl toolchain).
- If you'd rather have a dynamically linked binary that matches RHEL 9's
  GLIBC 2.34 exactly (e.g. for closer parity with system libc), build inside
  a `rockylinux:9`/`almalinux:9` container targeting
  `x86_64-unknown-linux-gnu` instead of using the musl target. The musl
  build above is generally preferable since it has no GLIBC constraint at
  all.
