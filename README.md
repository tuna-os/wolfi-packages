# wolfi-packages

This repository holds the [melange](https://github.com/chainguard-dev/melange) recipes for the
packages that [Wolfi](https://github.com/wolfi-dev) does not ship and the tunaOS `wolffish`
variant needs. The epic is [tunaOS#5345](https://github.com/tuna-os/tunaOS/issues/5345).

[Construct](https://github.com/Construct-Linux/os) (Apache-2.0, GNOME 51 on Wolfi) is the main
reference. Copy its recipes where they fit, and keep its notice (see below).

## Layout

| Path | What |
|---|---|
| `recipes/<name>.yaml` | One melange recipe. `package.name` is the file name. |
| `recipes/<name>/` | Patches and files for that recipe, if it has any. |
| `scripts/build.sh` | Builds recipes into `packages/<arch>/`, a local apk repository. |
| `scripts/oras_distribution.py` | Packs the repository as an OCI image and pulls it back (from tunaos-packages). |
| `tests/` | Tests for the scripts. Run `python3 -m pytest tests`. |
| `scripts/order.py` | Gives the build order from the dependencies between recipes. |
| `NOTICE` | Attribution for recipes derived from Construct, and for copied scripts. |

`packages/`, `.cache/`, `logs/` and the key `melange.rsa` are local only. Git ignores them.

## Build one recipe

You need podman (or docker with `CONTAINER=docker`) and python3 with PyYAML. melange runs in a
container with `--privileged`.

```sh
scripts/build.sh dracut          # one recipe
scripts/build.sh --all           # every recipe, dependencies first
scripts/build.sh --changed recipes/ostree.yaml   # ostree and all that need it
```

The script makes a throwaway key `melange.rsa` on first use. It runs `melange build`, then
`melange test`. Packages go to `packages/x86_64/` with a signed `APKINDEX.tar.gz`.

To try the packages in a Wolfi container:

```sh
podman run --rm -v "$PWD:/w:ro" cgr.dev/chainguard/wolfi-base:latest@sha256:88a20e2d017bd20cdc0cb3910de603e7bea9512a6c351a8dd3c9df212ab03d73 \
  sh -c 'cp /w/melange.rsa.pub /etc/apk/keys/ && apk add --repository /w/packages bootc && bootc --version'
```

## Dependencies between recipes

A recipe needs another recipe when it names one of that recipe's packages or subpackages. The
name can be in `environment.contents.packages` (build time) or in
`package.dependencies.runtime`. Write the plain package name, as for a Wolfi package. Do not
add a version unless you need one.

`scripts/order.py` reads these names and sorts the recipes. A name that no recipe makes comes
from Wolfi. A cycle stops the build.

`build.sh` adds `packages/` as an extra repository for every build. So a recipe gets the local
`ostree-dev` in place of nothing, and a local `systemd` or `mesa` in place of Wolfi's. To
override a Wolfi package, keep Wolfi's package and subpackage names and set an `epoch` above
Wolfi's. apk takes the newest version across repositories, so a lower epoch loses to Wolfi's
package without an error.

## Rules for a recipe

- **Wolfi first.** Before you write a recipe, check the index: `curl -sL
  https://packages.wolfi.dev/os/x86_64/APKINDEX.tar.gz | tar xzO APKINDEX | grep -x 'P:<name>'`.
- **Pin the source.** Use `fetch` with `expected-sha256`, or `git-checkout` with an
  `expected-commit`. For a fork, pin the commit and name each fix it carries in a comment.
- **Say why.** A comment at the top says what Wolfi lacks or does wrong.
- **Test.** Each recipe has a `test:` block that runs the program or checks a file it must ship.
- **Construct recipes.** Start the file with a comment that names the Construct path and
  commit, and what you changed. Add the file to `NOTICE`. Do not copy files from a repository
  that has no license.
- **x86-64 level.** Do not use Construct's `x86-64-v3` flags. tunaOS builds `linux/amd64`
  (baseline), so recipes build for baseline x86-64.

## CI

`.github/workflows/build.yml` runs on each pull request and in the merge queue. It builds the
changed recipes, every recipe that needs them and the in-repo recipes they build on, in order,
with a throwaway key. A change to `scripts/` or the workflow builds every recipe. Then it
installs every package it built into `wolfi-base`, so a missing runtime dependency fails the
check. It publishes nothing.

## Publish

`.github/workflows/publish.yml` builds every recipe and pushes the repository to
`ghcr.io/tuna-os/wolfi-packages:x86_64` as an OCI image, with `oras`. This is the shape of
[projectbluefin/utah-packages](https://github.com/projectbluefin/utah-packages). The image holds
the repository under `/repository`, with the public key `melange.rsa.pub` next to
`x86_64/`. tunaOS pins the image by digest in `image-versions.yaml` and mounts it in
`Containerfile.wolfi`. The digest pin is what makes the key trusted.

The workflow runs only on `workflow_dispatch`. A publish needs the owner's OK.
