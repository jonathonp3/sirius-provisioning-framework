# Atomic Handoff

Use atomic handoff when a user service produces an artifact that a root service
will consume, or when a provisioning script deploys a file that another
process may read.

## Required sequence

Write to a temporary name in the destination directory, flush it, then rename:

```bash
podman cp container:/tmp/artifact.tar.gz \
  /run/user/1000/cache/artifact.tar.gz.tmp
sync /run/user/1000/cache/artifact.tar.gz.tmp
mv -f /run/user/1000/cache/artifact.tar.gz.tmp \
  /run/user/1000/cache/artifact.tar.gz
```

The path unit watches only the final filename. It never sees `.tmp`, and `mv`
makes the complete file appear in one operation.

## Why each step matters

| Step | Purpose |
| --- | --- |
| `.tmp` suffix | Prevent a path unit from triggering during the write |
| `sync` | Ensure the contents are written before the rename |
| `mv -f` | Atomically rename the complete file over the destination |
| Path unit | Trigger root deployment only after the final name exists |

A direct copy or write to the final path can expose a partial file. `/tmp` is
not suitable for the handoff: its sticky-bit semantics can block the root
consumer. Use `/run/user/1000/cache/<package>/` instead: it is user-owned,
root-readable, and in memory.

## Root deployment contract

1. The user service builds/writes the archive under the cache directory.
2. The root path unit watches the final archive path.
3. The root deploy service verifies the archive, consumes it, and removes the
   final archive and any leftover `.tmp` file.
4. The deploy service installs runtime files and starts or enables the real
   services.

Do not point the path unit at the `.tmp` file. Do not copy from user space
directly into root-owned state from the user service.

## Blueprint and unit deployment

The same principle applies when the provisioning script copies runtime units
from `/usr/share/sirius-os/<package>/` into `/etc/systemd/system/`. Copy to a
`.tmp` name and rename with `mv -f` so systemd never scans a partially written
unit during `daemon-reload`.

## Related

- [User-to-root handoff](user-to-root-handoff.md)
- [Verified implementations](verified-implementations.md)
*** End Patch
