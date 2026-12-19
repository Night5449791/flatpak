# Night5449791 Flatpak remote

One Flatpak OSTree remote for all apps under `io.github.Night5449791.*`.

## Install

```bash
flatpak remote-add --if-not-exists Night5449791 \
  https://night5449791.github.io/flatpak/night5449791.flatpakrepo
flatpak install Night5449791 io.github.Night5449791.Soberium
```

## Publish

Run the `Publish Flatpak remote` workflow with a Soberium ref:

```bash
gh workflow run publish.yml -f source_ref=main
gh workflow run publish.yml -f source_ref=v0.54.0
```

A `v*` tag moves the app's `stable` branch; a branch or commit only updates
`master`. Every run pulls the refs already on the live remote before adding the
new build, so other apps in the remote stay available.

The workflow deploys `night5449791.flatpakrepo` and `repo/` to GitHub Pages.
To add another app, build its OSTree repo in the same workflow and `pull-local`
its refs into `site/repo` before `flatpak build-update-repo`.
