# Agent guide

Read `README.md` first. It has the layout, the build command and the rules for a recipe.

## Work split

The epic is [tunaOS#5345](https://github.com/tuna-os/tunaOS/issues/5345). Each desktop has a
sub-issue there. One agent works on one desktop. Keep to the recipes for your desktop, and open
one pull request for each small group of recipes.

## Before you write a recipe

1. Check that Wolfi does not have it: `curl -sL https://packages.wolfi.dev/os/x86_64/APKINDEX.tar.gz | tar xzO APKINDEX | grep -x 'P:<name>'`.
2. Check that this repository does not have it: `ls recipes/`.
3. Check Construct (`https://github.com/Construct-Linux/os`, `recipes/`). If it has the recipe,
   copy it and add the header and the `NOTICE` line (README, "Rules for a recipe").
4. For KDE, XFCE and Pantheon parts, read the BuildStream elements in tuna-os/tromso,
   tuna-os/brussels and tuna-os/athens for pins, flags and patches.
5. Do not copy from a repository with no license (for example the vaskozl repositories).

## Shared recipes

Two desktops can need the same recipe (mesa, PipeWire, systemd, the GTK stack). Before you add
one, search open pull requests for it. If another pull request adds it, build on that branch or
wait for its merge. Do not add a second copy.

## Checks

- `python3 -m pytest tests` for the scripts.
- `scripts/build.sh --changed <recipe files>` builds and tests the recipes and what they touch.
- The `Build` workflow must pass before a merge. Merge through the merge queue.

## Publish

Never run `publish.yml` without the owner's OK. Never push to R2.
