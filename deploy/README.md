# Deployment

Deployments are grouped by how Joeypedia gets built, not by the
technology inside them. Each subdirectory is self-contained: it owns
its units, its install notes and its assumptions.

- [`systemd-rootless-podman/`](systemd-rootless-podman/) — a
  user-level systemd timer invoking a rootless Podman container as a
  run-once batch job. The only supported variant today.

## Configuration

[`build.env.example`](build.env.example) at this level is the shared
configuration template: its keys and values are deployment-neutral.
Each variant's README states where the configured copy must live; the
systemd variant expects `~/.config/joeypedia/build.env`.

The configured file is **not** committed anywhere: it carries
per-machine paths and a contact address. Copy the example and edit
the copy.

If a second variant is added later, lift the shared keys into a
proper common file at that point — with two concrete consumers in
hand, not before. The systemd variant can already consume a layered
setup natively (repeat `EnvironmentFile=`, later files win, prefix a
path with `-` to make a file optional), so the mechanism is ready
when it is needed.
