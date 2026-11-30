# Release verification — 0.0.15

## Scope and preservation

Release 0.0.15 builds on the cleaned 0.0.14 main-branch history. It increments the version once and publishes a matching Linux executable, complete project ZIP, build information, and SHA-256 checksums. No historical version or commit is replaced by this release.

Listener runtime source, configuration format/examples, MQTT/HA behavior, command dispatch, status-topic guards, service settings, shell helpers, tests, dependency pins, build wrapper, and PyInstaller spec are unchanged. The source and frozen executable read the same VERSION resource. README retains both original disclaimer texts.

The existing build contract is preserved: dist/ contains exactly SnapBeforeWatchTower and README.md. Build-only work remains in .pyinstaller-build/. The tracked executable is rebuilt for this version; manifest.sha256 now covers both dist files as well as the source files, excluding only the manifest itself.

## Build and target

- Built with the unchanged build-pyinstaller.sh and mqtt-listener.spec.
- Python 3.14.4; pinned PyInstaller 6.22.3 and paho-mqtt 2.1.0, installed in the project's isolated build environment.
- Linux x86-64 ELF executable. The highest GLIBC symbol version referenced across bundled ELF files is 2.38; use a compatible glibc 2.38+ system. Other operating systems and distributions were not tested.
- The wrapper's real build completed, verified the exact two-file dist layout, and successfully ran the frozen --help and --version checks.

## Checks performed

- All 52 existing offline unit tests passed in the release checkout and again after extracting the full release ZIP. MQTT and configured subprocess launches are mocked by the tests.
- Five Python/spec files compiled and five Bash scripts passed bash -n.
- Source CLI --help and --version passed with the installed Paho dependency. Frozen --help and --version passed; the executable reports 0.0.15. Missing configuration exits with argparse status 2 before connecting.
- All original project paths are accounted for. Only VERSION, README.md, VERSIONING.md, commented_code_map.md, VERIFICATION.md, manifest.sha256, and the tracked executable changed.
- Release ZIP CRC, exact manifest, executable permissions, embedded SHA256SUMS and original project manifest are checked after extraction. Git data, build caches, temporary files, private backups and local runtime configuration are excluded.
- The full executable, all 49 CArchive entries, 149 compressed PYZ streams and 155 ZIP members were statically inspected as 356 scan units. No identified personal identity values, user home/build paths, private-key headers, recognized token patterns or credential-bearing URLs were found. Vendor attribution and standard-library examples remain.
- The release commit and tag use the verified public GitHub identity. Release history descends from the cleaned branch; old PR refs are not part of the release ancestry.

## Limits

No live MQTT broker or Home Assistant connection, real configured command, systemd installation, shutdown/reboot helper, or Docker operation was performed. The executable was run only for informational/error-exit CLI checks. Static privacy scanning is not exhaustive native disassembly, malware analysis, or proof against arbitrary obfuscation.

GitHub-managed old PR refs and previously cached commits may still retain pre-cleanup identity data; publishing this clean release does not purge those references. Checksums detect changes and are not a publisher signature. Linux libraries, shell/system utilities, service configuration, external command helpers and permissions still need to be compatible with the target machine.
