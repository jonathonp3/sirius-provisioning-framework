# Sirius Provisioning Framework (SPF)

SPF is a systemd-based pattern for RPMs installed on rpm-ostree systems that
need post-install work to happen in the next deployment rather than in the
package's scriptlets on the live machine.

Use this repository as the scan-first reference before writing an RPM that
needs to:

- create missing users, groups, or runtime directories;
- enable, start, or configure services on the live system;
- fetch or build an upstream installer or artifact;
- install scripts, services, or state that rpm-ostree does not track;
- clean up runtime state after `rpm-ostree remove`.

SPF is not a library or a daemon. It is a set of RPM packaging conventions,
systemd units, and provisioning scripts that works on Silverblue, Kinoite,
Bazzite, and other rpm-ostree/BlueBuild deployments.

## Start here

Read [AGENTS.md](AGENTS.md) first. It is the integration contract for an agent:
when to use SPF, required files, lifecycle, pitfalls, and the live test cycle.

The copyable starting point is [examples/template](examples/template); the
detailed reference material is under [docs/](docs/).

## Lifecycle

1. The RPM ships static files under `/usr`: provisioning trigger units,
   `sysusers.d`/`tmpfiles.d` definitions, blueprint service units, and scripts.
2. On the next deployment boot, systemd runs the vendor-layer provisioning
   triggers. They deploy runtime units into `/etc` with atomic writes, create
   runtime state, and enable the real services.
3. Runtime units SPF deploys live in `/etc`, and services already supplied by
   the base image are enabled there at first boot. The administrator can
   inspect, disable, or override them; their unit files remain package-owned
   unless SPF deployed a copy.
4. A dormant uninstaller, generated at first boot and stored in `/etc`, waits
   for the RPM to be removed. On the following deployment boot it cleans up
   files, symlinks, services, and state that rpm-ostree does not own.

The vendor layer carries the one-shot provisioning trigger and any base-image
unit definitions. Persistent SPF runtime units, enablement, and configuration
belong in `/etc`.

## Service activation

There are two service cases:

| Case | Unit file | Activation |
| --- | --- | --- |
| Unit supplied by an SPF package | Blueprint under `/usr/share/sirius-os/<package>/`, deployed by provisioning to `/etc/systemd/system/` | Enable from first-boot provisioning after the copy |
| Unit already supplied by the base image or another RPM (for example `sshd`, `docker`, or `tailscaled`) | Package-owned under `/usr/lib/systemd/system/` | Enable from first-boot provisioning with `systemctl enable --now` |

For units already present in the image, enabling them during image build (for
example with a BlueBuild module) makes activation part of the image. Enabling
them from the first-boot provisioner instead makes it a runtime action:
`systemctl enable --now` writes the enablement symlinks under
`/etc/systemd/system/` and starts the service. The unit file remains
package-owned, while the administrator can still disable the service, add
`/etc/systemd/system/<unit>.d/` drop-ins, or replace the unit.

Do not mask these services; masking is unnecessary to keep control of them.
Leaving the unit visible and enabling it into `/etc` keeps the decision
reversible. For services that must succeed, let a failed enable/start fail the
provisioner so the marker is not written; only suppress errors for deliberately
optional services.

The provisioning trigger itself is the exception: it is enabled in the vendor
layer so it runs once on the first boot, and only target services are enabled
at runtime. [wolf-os](https://github.com/jonathonp3/wolf-os) uses this pattern:
its `wolf-os-provision.service` runs once, and `wolf-os-provision.sh` enables
`sshd`, `docker`, `wolf-os-optimization`, and `tailscaled` before writing
`/etc/wolf-os/wolf-os-provisioned`.

## Required pieces

- `sysusers.d` and `tmpfiles.d` definitions for missing groups and directories.
- Provisioning scripts in `/usr/libexec/sirius-os/`.
- Blueprint runtime units in `/usr/share/sirius-os/<package>/`.
- Vendor-layer first-boot provision and uninstall-provision units.
- A provisioning marker so first-boot work runs once.
- A dormant uninstaller generated at runtime, not shipped in the RPM.
- A user-to-root handoff when a user service must fetch or build an artifact for
  root; use the staged-cache and systemd path-unit pattern from the template.

The exact required layout is in
[docs/SPF-package-schematic.md](docs/SPF-package-schematic.md).

## Reference implementations

| Reference | Use it for |
| --- | --- |
| [`examples/template`](examples/template) | Starting a new package |
| [`sirius-os-virtualization`](https://github.com/jonathonp3/sirius-os-virtualization) | Groups, tmpfiles, service activation, NAT setup |
| [`sirius-os-pia-installer`](https://github.com/jonathonp3/sirius-os-pia-installer) | Full user-to-root handoff, upstream fetch/build, timers, offline handling |
| [`sirius-os-protonvpn`](https://github.com/jonathonp3/sirius-os-protonvpn) | Dormant-uninstaller cleanup and the upstream-repo prerequisite |
| [`wolf-os`](https://github.com/jonathonp3/wolf-os) | First-boot activation of services already supplied by the base image; vendor-enabled one-shot trigger |

The READMEs and package sources in those repositories are part of the reference
material. Keep `docs/verified-implementations.md` open when choosing a model.

## Reference map

- [AGENTS.md](AGENTS.md) — agent integration contract and checklist
- [examples/template](examples/template) — starting scaffold
- [docs/SPF-package-schematic.md](docs/SPF-package-schematic.md) — required files and lifecycle
- [docs/architecture.md](docs/architecture.md) — the four pillars
- [docs/blueprint-provisioning.md](docs/blueprint-provisioning.md) — `/usr` blueprints to `/etc` runtime units
- [docs/vendor-layer.md](docs/vendor-layer.md) — vendor trigger vs runtime service
- [docs/dormant-uninstaller.md](docs/dormant-uninstaller.md) — cleanup after rpm-ostree removal
- [docs/user-to-root-handoff.md](docs/user-to-root-handoff.md) — user fetch/build to root deployment
- [docs/atomic-handoff.md](docs/atomic-handoff.md) — `.tmp` → `sync` → `mv -f`
- [docs/verified-implementations.md](docs/verified-implementations.md) — tested examples and failure modes

## Origin

SPF began with two rpm-ostree problems. PIA VPN needed its upstream installer
fetched and installed on Silverblue. The virtualization packages needed
runtime setup that rpm-ostree post-install scriptlets could not perform in the
new deployment. I built the framework to solve both; Proton VPN later added a
clean dormant-uninstaller reference.

I used DeepSeek Chat to build it, never an agent. All the testing over the
weeks was manual. LLMs at the time struggled to grasp the rpm-ostree
deferred-provisioning problem, and this was not produced by an agent in a
prompt. Now that I use an agent myself, this repository is the reference the
agent should scan when I need to create an RPM with post-install setup.

## License

GPLv3. See [LICENSE](LICENSE).
