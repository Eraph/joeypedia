# systemd deployment (rootless Podman)

Units and configuration for the scheduled, self-hosted Joeypedia ZIM
build. The build is a run-once batch job: a oneshot service that
invokes a fresh container, triggered by a user-level timer.

## Rootless Podman

This deployment assumes **rootless Podman**: containers run as your
own user, started by a user-level systemd session (no `sudo`, no
`--user` tricks, no daemon socket access). Storage, image registries
and network ports all resolve to your user, and `podman` commands work
without elevation.

A **rootful Podman or Docker** setup will require adjustments: the
units move to a system location (e.g. `/etc/systemd/system/` instead
of `~/.config/systemd/user/`, via `systemctl` without `--user`),
`%h` resolves differently (to the service user's home, typically
`/root`, rather than your own), and volume paths must be readable by
the container's effective user. None of these are handled here; see
the parent [`deploy/`](../) README if you are building such a variant.

## Conventions

- `$REPO` below means **wherever this repository is cloned on your
  machine**, e.g. `~/repos/joeypedia`. Substitute your real checkout
  path wherever the placeholder appears.
- `$DATA` below means **your local working directory for this
  deployment**, e.g. `~/pods/joeypedia-scraper`. It holds the
  article list and the accumulated output ZIMs. `build.env`'s
  committed example uses `$DATA`-style paths by default.
- `~/.config/joeypedia/build.env` is the one path the service
  expects to find the environment file at — `%h/.config/joeypedia/` —
  since systemd specifiers don't expand inside that file itself.

## Files

- `joeypedia-build.service` — the oneshot build; loads configuration
  from an environment file and runs the scraper container
- `joeypedia-build.timer` — the weekly schedule; the only unit that is
  enabled
- the shared template [`../build.env.example`](../build.env.example) —
  copy it and personalise the copy

The environment file is **not** committed: it carries per-machine
paths and a contact address. Copy the example and edit the copy.

## Install

1. Copy the configuration and personalise it:

       mkdir -p ~/.config/joeypedia
       cp $REPO/deploy/build.env.example ~/.config/joeypedia/build.env
       edit ~/.config/joeypedia/build.env

   Set `ADMIN_EMAIL` to a real address (it identifies you to Wikimedia
   in the scraper's User-Agent) and `LIST_DIR`/`OUTPUT_DIR` to your
   actual `$DATA` paths. Specifiers like `%h` do not expand inside the
   file, so write absolute paths.

2. Make the units visible to systemd (copy or symlink; adjust the
   source path to your real `$REPO` checkout):

       mkdir -p ~/.config/systemd/user
       ln -s $REPO/deploy/systemd-rootless-podman/joeypedia-build.service ~/.config/systemd/user/
       ln -s $REPO/deploy/systemd-rootless-podman/joeypedia-build.timer  ~/.config/systemd/user/

3. Load and enable:

       systemctl --user daemon-reload
       systemctl --user enable --now joeypedia-build.timer

4. Check the schedule is registered:

       systemctl --user list-timers joeypedia-build.timer

## First-run test

Run the service manually instead of waiting for the schedule:

    systemctl --user start joeypedia-build.service
    journalctl --user -u joeypedia-build.service -f

A successful run leaves a `.zim` file in `OUTPUT_DIR` (or in a
`/output` bind-mount of your choosing) and prunes older builds beyond
`RETAIN_COUNT`.

## Adjusting the schedule

`OnCalendar` cannot read the environment file. Change the schedule
with a per-user drop-in rather than editing the repo file:

    systemctl --user edit joeypedia-build.timer

## Design notes

- The service is deliberately **not** enabled at boot; only the timer
  is. The service exists to be triggered.
- `TimeoutStartSec=6h` guards against systemd's short default start
  timeout killing a long build.
- `--replace` on the container run clears a stale container name left
  behind by a crashed previous run.
- Failed timers: the `ExecStartPre` check fails loudly in the journal
  if the article list is missing or empty, rather than producing an
  empty ZIM.
