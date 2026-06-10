# rootless-quadlet

An Ansible playbook that kickstarts a rootless
[Podman](https://podman.io/) + [Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
environment on a Linux host.

It is **not** a full Quadlet deployment for any one application — every
app's container, volume, and network needs are different. It just
provides the foundation: a dedicated system user, the right kernel
namespace mappings, SELinux context, and the directory where rootless
Quadlet unit files live, so you can drop in your own units and run them
as a non-root service.

## What it sets up

- A system user (default `containeruser`) for running rootless Quadlets.
- `loginctl enable-linger` so the user's systemd services survive logout.
- A fresh 65536-wide `subuid`/`subgid` range for user-namespace mapping.
- SELinux: `user_home_dir_t` on the home dir, `httpd_can_network_connect`
  boolean on.
- `~/.config/containers/systemd/` — the directory rootless Podman scans
  for Quadlet unit files.
- `podman` and `nginx` (nginx is included as a simple reverse proxy in
  front of the rootless containers; replace it with whatever proxy you
  prefer).

## Requirements

- RHEL / Fedora / CentOS Stream (uses `podman`, `nginx`, and SELinux
  booleans).
- Ansible + the `community.general` collection
  (`ansible-galaxy collection install -r collections/requirements.yml`).

## Usage

```sh
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook -i <inventory> env-setup.yml
```

Once the playbook has run, drop your Quadlet `.container` / `.volume` /
`.network` / `.pod` files into
`/var/lib/containeruser/.config/containers/systemd/`, then start them
under that user's systemd instance (e.g.
`machinectl shell containeruser@.host systemctl --user start <unit>`).

## Next steps

Write your own Quadlet unit files for your application and a role or
playbook that templates them onto the host owned by `containeruser`.
This repo intentionally stops at the foundation.
