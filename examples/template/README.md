# SPF package template

Replace every `template` identifier with the new package name, then fill in the
manifest, provisioning scripts, and systemd units for the actual workload.

Keep the static vendor files in `/usr` and let the first-boot provisioner create
and enable runtime units under `/etc`. The dormant uninstaller must be generated
at runtime, never shipped in `%files`.

See [AGENTS.md](../../AGENTS.md) for the integration contract and test cycle.
