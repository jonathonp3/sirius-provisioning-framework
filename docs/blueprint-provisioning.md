# Blueprint Provisioning

Blueprint provisioning keeps runtime service definitions in the package-owned
`/usr` tree and copies them into the administrator-owned `/etc` tree at the
start of the new deployment.

## Why it is needed

`/usr` is read-only at runtime on rpm-ostree systems. Packages deploy static
units, scripts, and templates there, but services that the administrator must be
able to disable or modify belong in `/etc`.

- `/usr/lib/systemd/system/` contains only the vendor-layer provisioning
  trigger.
- `/usr/share/sirius-os/<package>/` contains the runtime unit templates.
- `/etc/systemd/system/` and `/etc/systemd/user/` receive the deployed runtime
  units and enablement symlinks.

The administrator can then inspect, edit, disable, or replace the runtime units
without rebuilding the image.

## Flow

1. The RPM installs trigger units, scripts, and blueprint unit templates under
   `/usr`.
2. On the next deployment boot, the vendor trigger runs the provisioning
   service.
3. The provisioning script copies the blueprints into `/etc` using `.tmp` then
   `mv -f`, reloads systemd, and enables the runtime services.
4. The script writes its provisioning marker so the step runs once.
5. On package removal, the dormant uninstaller removes deployed units,
   enablement symlinks, markers, and runtime state.

Groups and directories are separate from service blueprints: `sysusers.d` and
`tmpfiles.d` entries are installed under `/usr/lib/sysusers.d/` and
`/usr/lib/tmpfiles.d/` and processed by systemd. The provisioning script handles
the pieces that depend on the live system or on user services.

## Blueprint locations

- Runtime unit templates: `/usr/share/sirius-os/<package>/`
- Provisioning and deploy scripts: `/usr/libexec/sirius-os/`
- Groups: `/usr/lib/sysusers.d/sirius-os-<package>.conf`
- Directories: `/usr/lib/tmpfiles.d/sirius-os-<package>.conf`
- First-boot triggers: `/usr/lib/systemd/system/<package>-provision.service` and
  `<package>-uninstall-provision.service`

The template package shows the full wiring. The larger implementations show the
two variants:

- `sirius-os-virtualization`: group and directory definitions plus service
  activation and default-network setup.
- `sirius-os-pia-installer`: user-level fetch/build, path-unit handoff, root
  deployment, and update timers.

## Boundary rule

Keep live configuration in `/etc`. Do not leave administrator-facing runtime
services or markers in `/usr`, and do not have the package's `%files` own the
generated dormant uninstaller: rpm-ostree removes package-owned files when the
package is removed, and the uninstaller must survive until the next boot.
