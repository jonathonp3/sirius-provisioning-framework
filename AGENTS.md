# AGENTS.md - SPF integration reference

This repository is the reference for building or modifying an RPM for an
rpm-ostree/BlueBuild system when the package needs post-install work. Scan this
file before implementing. Use the SPF pattern instead of runtime work in
`%post`, `%preun`, or `%postun`.

## When SPF is required

Use SPF when the RPM must, on the live deployment:

- create missing users, groups, or directories with specific ownership;
- enable, start, or configure services;
- fetch or build an upstream installer or runtime artifact;
- place scripts, services, or configuration in `/etc` outside rpm-ostree's
  package ownership;
- set up user-level services, timers, linger, or a user-to-root handoff;
- remove runtime state, units, symlinks, or user state after
  `rpm-ostree remove`.

For a conventional mutable Fedora system, `%post` can do this directly. This
repository targets rpm-ostree, where package scriptlets do not run against the
live new deployment.

## Non-negotiable invariants

1. **`/usr` is package-owned; `/etc` is runtime-owned.** Ship static blueprints,
   scripts, and trigger units under `/usr`. Deploy runtime units and
   configuration into `/etc`.
2. **Vendor units are triggers only.** The units in
   `/usr/lib/systemd/system/` should bootstrap provisioning or uninstall
   cleanup. Real long-running services must run from `/etc/systemd/system/` so
   the administrator can change or disable them.
3. **First-boot provisioning is conditional and idempotent.** Guard it with a
   marker such as `ConditionPathExists=!/etc/<package>/provisioned`, write the
   marker only after success, and make the scripts safe to rerun.
4. **The dormant uninstaller is generated at runtime, never shipped in
   `%files`.** Files owned by the RPM disappear during `rpm-ostree remove`;
   files created at runtime in `/etc` persist. See
   [docs/dormant-uninstaller.md](docs/dormant-uninstaller.md).
5. **The uninstaller triggers on the package's disappearance.** Use
   `ConditionPathExists=!/usr/libexec/sirius-os/<package>-provision.sh` (or the
   equivalent shipped script) so cleanup runs on the boot after removal and not
   before.
6. **Remove enablement symlinks explicitly.** Deleting the target unit does not
   remove the symlink. The uninstaller must remove both, then run
   `systemctl daemon-reload`.
7. **Use atomic writes.** Deploy files with `.tmp` → `sync` → `mv -f` so
   systemd never observes a partially written unit.
8. **Use systemd conditions for absence.** A deploy unit should carry
   `ConditionPathExists=/usr/libexec/sirius-os/<package>-deploy.sh` so the
   removal boot skips it instead of failing on a missing script.
9. **User-to-root handoffs go through a path unit.** Stage a user-built archive
   under `/run/user/1000/cache/...`, atomically rename it into place, and let a
   root path unit trigger deployment. Do not copy into root-owned areas from
   the user service.
10. **Test the full live cycle.** Build/layer with `rpm-ostree install`, reboot,
    verify runtime state, remove with `rpm-ostree remove`, reboot again, verify
    cleanup, then reinstall once more. A local `rpmbuild` or a build chroot is
    not sufficient.

## Package layout

Copy and rename [examples/template](examples/template). The expected shape is:

```text
sirius-os-<package>/
├── spec/sirius-os-<package>.spec
├── sysusers.d/<package>.conf
├── tmpfiles.d/<package>.conf
├── usr-share/<package>/
│   ├── <package>-*.service
│   ├── <package>-*.timer
│   └── <package>-*.path
├── libexec/
│   ├── <package>-provision.sh
│   ├── <package>-deploy.sh        # only for user-to-root handoff
│   └── <package>-uninstall-provision.sh
└── systemd/
    ├── <package>-provision.service
    └── <package>-uninstall-provision.service
```

The installed layout uses:

- `%{_datadir}/sirius-os/<package>/` for blueprint runtime units;
- `%{_libexecdir}/sirius-os/` for provisioning/deploy scripts;
- `%{_sysusersdir}/` and `%{_tmpfilesdir}/` for identity and directory setup;
- `%{_unitdir}/` for the vendor-layer trigger units.

Use the package name consistently in every file, unit, marker, directory, and
`ConditionPathExists` path. Do not use generic names like `deploy.service`.

The schematic and annotated template are authoritative:

- [docs/SPF-package-schematic.md](docs/SPF-package-schematic.md)
- [examples/template](examples/template)

## Lifecycle to implement

1. Package installation layers the vendor files into the next deployment.
2. On the next boot, the vendor-layer provision service runs. It:
   - deploys blueprint units from `/usr/share/sirius-os/<package>/` into
     `/etc/systemd/system/` or `/etc/systemd/user/`;
   - enables runtime services and timers;
   - creates any runtime directories or state;
   - writes the provisioning marker.
3. The vendor-layer uninstall-provision service runs separately. It writes a
   dormant uninstaller into `/etc` and enables it, then gets out of the way.
4. Runtime services run from `/etc`. A user timer/path pair may build an
   artifact and hand it to a root deployment service.
5. On `rpm-ostree remove`, the package-owned `/usr` files disappear. The
   dormant uninstaller remains in `/etc`; its condition becomes true on the
   next boot; it removes package-created runtime state, units, and symlinks,
   then removes itself.

## Agent procedure

1. Identify the live-system work that `%post` cannot do. Use the smallest set
   of SPF pillars that covers it.
2. Choose the closest implementation:
   - [sirius-os-virtualization](https://github.com/jonathonp3/sirius-os-virtualization)
     for groups, tmpfiles, service activation, and NAT setup;
   - [sirius-os-pia-installer](https://github.com/jonathonp3/sirius-os-pia-installer)
     for user-to-root handoff, upstream fetch/build, timers, update detection,
     and offline handling;
   - [sirius-os-protonvpn](https://github.com/jonathonp3/sirius-os-protonvpn)
     for a focused dormant-uninstaller cleanup.
3. Copy [examples/template](examples/template) and rename every identifier.
4. Wire the package files in the RPM spec. Keep all `/etc` and `/var` outputs
   out of `%files`; install only the static vendor assets and vendor trigger
   units there.
5. Write provisioning scripts with `set -euo pipefail`, explicit failure
   guards for optional cleanup, fixed target paths, and no assumptions that a
   user is logged in.
6. Use explicit `ConditionPathExists` conditions rather than runtime
   `if`-fails for known absence cases.
7. Build a dormant uninstaller that removes package-created `/etc` files, unit
   enablement symlinks, runtime state under `/var`, and any user-level state
   the package's user services created (for example under
   `~/.local/state/sirius-os/`).
8. Add a provisioning marker after successful deployment. Never advance a
   version or check stamp after a failed fetch/build.
9. Test the live install, reboot, verify, remove, reboot, cleanup, and reinstall
   cycle. Check `systemctl --failed`, unit symlinks, marker files, user state,
   and network access after removal.

## User-to-root handoff

When a user service fetches or builds software for root:

- run the fetch/build as the primary user (for example in Distrobox or
  Podman);
- write the archive to the user-controlled cache;
- use `.tmp` → `sync` → `mv -f` before the root path unit sees it;
- let a root path unit trigger the deploy service;
- have the deploy service verify and consume the archive, then remove it;
- make the user service exit non-zero on failure and leave the retry marker
  absent.

Do not kickstart the first extraction from the root provisioner. Let the user
timer own the first run. The timer controls when in the boot to attempt work;
the script's stamp controls whether the attempt performs a network/build.

## Cleanup requirements

For every package that creates runtime state:

- stop and disable runtime services;
- remove deployed runtime units and paths;
- remove enablement symlinks, including user timer symlinks;
- remove markers and package-specific state under `/etc` and `/var`;
- remove package-created user state when known and safe;
- remove the uninstaller service, task script, and its enablement symlink;
- run `systemctl daemon-reload` at the end.

Use guarded commands such as `systemctl disable --now X 2>/dev/null || true`,
`rm -f ...`, and `rmdir parent 2>/dev/null || true` so removal is idempotent
under `set -e`.

## Known constraints and pitfalls

- `%post` and `%preun` do not run in the new deployment's live environment.
- Files owned by the package are removed on `rpm-ostree remove`; runtime files
  created in `/etc` are not. That is why the uninstaller must be generated, not
  packaged.
- A deploy unit that remains enabled when its script disappears will fail on
  the removal boot unless it has a `ConditionPathExists` guard.
- Removing a unit file does not remove its enablement symlink.
- User-level caches, stamps, and service files survive package removal unless
  the uninstaller removes them.
- `rpm-ostree` cannot satisfy a package's `Requires:` from a repository file
  shipped inside that same RPM. Seed the upstream repository before the
  install transaction; Proton VPN is the reference for this constraint.
- Always test against the actual target system. A successful SRPM or build
  does not validate deployment or cleanup.

## Source material

- [README.md](README.md) - short project overview and origin story
- [docs/architecture.md](docs/architecture.md) - the four pillars
- [docs/verified-implementations.md](docs/verified-implementations.md) -
  implementation details and failure modes
- [docs/dormant-uninstaller.md](docs/dormant-uninstaller.md) - the runtime
  cleanup contract
- [docs/user-to-root-handoff.md](docs/user-to-root-handoff.md) - staging and
  path-unit handoff
- [docs/atomic-handoff.md](docs/atomic-handoff.md) - atomic file deployment
- [docs/blueprint-provisioning.md](docs/blueprint-provisioning.md) and
  [docs/vendor-layer.md](docs/vendor-layer.md) - `/usr` blueprints and `/etc`
  runtime control
- [docs/spf-customization.md](docs/spf-customization.md) - adapting the pattern

SPF was built with DeepSeek Chat and manual testing, not an agent. Treat all
assumptions as needing live verification.
