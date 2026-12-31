# SPF Package Schematic

## Package layout

```text
sirius-os-<package>/
├── spec/
│   └── sirius-os-<package>.spec
├── sysusers.d/
│   └── <package>.conf
├── tmpfiles.d/
│   └── <package>.conf
├── usr-share/
│   └── <package>/
│       ├── <package>-*.service
│       ├── <package>-*.timer
│       └── <package>-*.path
├── libexec/
│   ├── <package>-provision.sh
│   ├── <package>-deploy.sh        # only for user-to-root handoff
│   └── <package>-uninstall-provision.sh
└── systemd/
    ├── <package>-provision.service
    └── <package>-uninstall-provision.service
```

Use the package name consistently in file names, systemd unit names, marker
paths, and `ConditionPathExists` paths.

## Components

| File | Purpose | Required |
| --- | --- | --- |
| `sysusers.d/<package>.conf` | Create groups that the base image lacks | Only when groups are missing |
| `tmpfiles.d/<package>.conf` | Create directories with the required ownership | Only when directories are needed |
| `usr-share/<package>/` | Runtime unit templates copied to `/etc` on first boot | Required for runtime services |
| `<package>-provision.sh` | Deploy templates, enable services, and write the marker | Required |
| `<package>-provision.service` | Run the provisioner on the next deployment | Required |
| `<package>-uninstall-provision.sh` | Generate the dormant uninstaller at first boot | Required for cleanup |
| `<package>-uninstall-provision.service` | Run the uninstaller provisioner on the next deployment | Required for cleanup |
| `<package>-extract.sh` | Build or fetch an artifact as the user | Only for user-to-root handoff |
| `<package>-extract.service` / `.timer` | Invoke the user fetch/build and schedule checks | Only for user-to-root handoff |
| `<package>-deploy.sh` | Consume a staged artifact as root | Only for user-to-root handoff |
| `<package>-deploy.path` | Watch for the staged artifact and trigger root deployment | Only for user-to-root handoff |

## Installed locations

| Source | Installed location |
| --- | --- |
| Provision/deploy scripts | `/usr/libexec/sirius-os/` |
| Blueprint runtime units | `/usr/share/sirius-os/<package>/` |
| Group definitions | `/usr/lib/sysusers.d/` |
| Directory definitions | `/usr/lib/tmpfiles.d/` |
| First-boot trigger units | `/usr/lib/systemd/system/` |
| Deployed runtime units | `/etc/systemd/system/` and `/etc/systemd/user/` |
| Runtime state | `/etc`, `/var`, and user state under the primary user's home |

## Lifecycle

1. The RPM is layered into the next deployment with the vendor files under
   `/usr`.
2. On the next boot, the provision service deploys runtime units into `/etc`,
   enables them, creates runtime state, and writes the provisioning marker.
3. The uninstall-provision service generates a dormant uninstaller under `/etc`
   whose condition is the absence of the package's provisioning script.
4. On `rpm-ostree remove`, the `/usr` files disappear. The dormant uninstaller
   runs on the following boot, removes package-created state and symlinks, and
   removes itself.
5. The optional user timer/path pair builds an artifact and hands it to a root
   deploy service.

## Required details

- Marker: `ConditionPathExists=!/etc/<package>/provisioned` on the provision
  service, written only after successful deployment.
- Deploy guard: `ConditionPathExists=/usr/libexec/sirius-os/<package>-deploy.sh`
  so the removal boot skips a missing deploy script.
- Dormant trigger:
  `ConditionPathExists=!/usr/libexec/sirius-os/<package>-provision.sh`.
- The uninstaller must remove its own service, task script, and enablement
  symlink, plus runtime units, markers, `/var` state, and any package-created
  user state.
- Runtime unit copies and staged artifacts use `.tmp` then an atomic rename.

The copyable implementation of this layout is
[examples/template](../examples/template). The integration and test contract is
[AGENTS.md](../AGENTS.md).
