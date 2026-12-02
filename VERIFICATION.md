# Next branch build verification — 2026-12-02

## Scope

This update is based on cleaned Next commit `ff544ea13da58534f7b3e83c4bac050170b20b49`. It adds `dependencies.txt`, documents explicit Python 3 venv steps, updates the existing build wrapper and ignore rules, and rebuilds the executable. No application release or tag is created; Next retains VERSION 0.0.14. Main's separate 0.0.15 release is unchanged.

Listener source, MQTT/Home Assistant behavior, command dispatch, config example, service, runtime helpers, PyInstaller spec, runtime dependency pin, tests and original README disclaimers are unchanged. `requirements-build.txt` forwards to `dependencies.txt` for existing callers.

## Build and checks

- A fresh Python 3.14.4 venv was created by the real build wrapper. Installation through `dependencies.txt` succeeded with paho-mqtt 2.1.0 and PyInstaller 6.22.3; `pip check` found no broken requirements.
- The real PyInstaller build succeeded and produced exactly `dist/SnapBeforeWatchTower` and `dist/README.md`. Source and frozen `--help`/`--version` checks passed; both report version 0.0.14. Missing config exits with status 2 before connecting.
- All 52 existing offline tests passed. MQTT and subprocess launches are mocked by these tests.
- All five Python/spec files compiled and all five Bash scripts passed `bash -n`.
- Git ignore checks cover the build venv, work files, pip/PyInstaller caches, common venv directories, legacy build paths, bytecode and additional dist output. Only the intended binary and README are allowed under dist. No venv or temporary build file is tracked.
- All 24 original tracked paths are retained; dependencies.txt is the sole added source path. `manifest.sha256` covers every other project file, including the executable and dependency list.
- Static inspection covered the whole executable, 49 CArchive entries, 149 compressed PYZ streams and 155 ZIP members (356 units). No original private identity value, personal home/build path, recognized token, private-key header or credential-bearing URL was found. Third-party attribution remains. This is not exhaustive native disassembly or proof against arbitrary obfuscation.

## Target and limits

The executable is Linux x86-64 ELF. Bundled ELF files reference GLIBC symbols up to 2.38; use a compatible glibc 2.38+ system. Other operating systems and distributions were not tested. PyInstaller bundles Python/Paho, while external config, helper scripts, shell/system utilities and permissions remain deployment requirements.

No live MQTT broker/Home Assistant connection, configured command, systemd action, Docker command or shutdown/reboot helper was executed. Help/version/missing-config checks were the only executable invocations. GitHub-managed old PR refs and cached old commits remain outside this cleaned branch ancestry.
