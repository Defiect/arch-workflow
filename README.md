# arch-workflow

Reusable GitHub Actions workflow for building, QA-ing, install-testing, and
releasing pacman packages (`.pkg.tar.zst`) from any repo that carries a
PKGBUILD. Extracted from the pattern used across my forks (diskonaut,
zrythm, ladybird).

## Usage

1. Add a `PKGBUILD` to your repo at `packaging/arch/PKGBUILD` (or anywhere,
   see `pkgbuild-path`). Requirements:
   - `source=("${pkgname}-${pkgver}.tar.gz")` with `sha256sums=('SKIP')` —
     the workflow generates this tarball via `git archive` and rewrites
     `pkgver` from `git describe --tags`.
   - `options=('!debug')` — the archlinux container otherwise splits out a
     `-debug` package.

2. Add a thin caller workflow:

```yaml
name: Release Linux x86_64

on:
  release:
    types: [published]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  arch-package:
    uses: Defiect/arch-workflow/.github/workflows/arch-package.yml@main
    with:
      pkgname: myproject
      build-packages: rust            # pacman deps needed to build
      smoke-test: myproject --version # runs in clean container post-install
      binary-tarball-paths: usr/bin/myproject  # optional plain tar.gz
```

3. Publish a release (any tag). The workflow builds the package at the
   tagged commit, namcap-QAs it, installs it in a pristine
   `archlinux:base-devel` container, runs your smoke test, and uploads
   `.pkg.tar.zst` + optional binary tarball + `SHA256SUMS` to the release.

On `workflow_dispatch` it does everything except the release upload
(artifacts are still available from the run page).

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `pkgname` | (required) | Must match `pkgname` in the PKGBUILD |
| `pkgbuild-path` | `packaging/arch/PKGBUILD` | PKGBUILD location |
| `build-packages` | `""` | Extra pacman packages for the build container |
| `smoke-test` | `""` | Command run after `pacman -U` in the test container |
| `binary-tarball-paths` | `""` | Installed paths to bundle as a plain tar.gz; empty disables |
| `namcap-strict` | `true` | Fail on namcap errors |
| `run-checks` | `true` | Set `false` to pass `--nocheck` to makepkg |
| `submodules` | `false` | Checkout submodules (`true`/`recursive`) |

## Outputs

- `pkgver`: the pacman-normalized version that was built
- `artifact-name`: workflow artifact containing the package files

## Example PKGBUILD (Rust project)

```bash
pkgname=myproject
pkgver=0.1.0
pkgrel=1
pkgdesc='...'
arch=('x86_64')
url='https://github.com/Defiect/myproject'
license=('MIT')
options=('!debug')
depends=('glibc' 'gcc-libs')
makedepends=('rust')
source=("${pkgname}-${pkgver}.tar.gz")
sha256sums=('SKIP')

build() {
    cd "${srcdir}/${pkgname}-${pkgver}"
    cargo build --release --locked
}

check() {
    cd "${srcdir}/${pkgname}-${pkgver}"
    cargo test --release --locked
}

package() {
    cd "${srcdir}/${pkgname}-${pkgver}"
    install -Dm755 "target/release/${pkgname}" "${pkgdir}/usr/bin/${pkgname}"
    install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
```
