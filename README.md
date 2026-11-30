# MQTT Listener with Command Execution

## ⚠️ Disclaimer / Liability

<a id="disclaimer-liability"></a>

[Link to this section](#disclaimer-liability)

**Use this script at your own risk.**

The author takes **no responsibility or liability** for any data loss, service disruption, misconfiguration, service outage, missed backups, credential exposure, or other damage that may occur from using this script.

Before running it in production, you **must**:

- Read the entire source code
- Understand exactly what it does (and what it does *not* do)
- Review and adapt it to your own environment
- Test it carefully in a non‑production setup

By using this script, **you accept full responsibility** for its effects.

⚠️ AI-assisted / vibe-coded experimental software. Use at your own risk.

## Disclaimer

[Link to this section](#disclaimer)

This project is AI-assisted / vibe-coded software created as a hobby project. It has not been professionally audited and may contain bugs, unsafe behavior, data-loss issues, security problems, or incorrect assumptions.

You are responsible for reviewing the code, testing it in a safe environment, making backups, and understanding what it does before using it on real data. The author is not responsible for damage, data loss, broken systems, security issues, or other problems caused by using this software.

----

## What the app does

The listener reads a text configuration file, connects to an MQTT broker, and subscribes to the configured topics. Incoming payloads are decoded as UTF-8 and stripped of leading/trailing whitespace. The resulting text is matched, case-sensitively, against the configured command names. A matching nonempty command starts in the background through `subprocess.Popen(command, shell=True)`.

The MQTT payload selects a configured command; it is not appended to that command. All command topics share the same command map. When enabled, the dedicated `online_topic` is reserved for status and ignored by command handling. Unknown payloads are logged and ignored. “Executed command in background” means process creation succeeded, not that the command completed successfully. The listener does not collect exit codes, publish command results, or wait for jobs to finish. An optional plain `online` announcement reports a successful MQTT connection. Optional Home Assistant MQTT discovery creates one device with a button for each nonempty command mapping; button names use the exact trimmed text before `=`.

This project targets Linux with Python 3 and `paho-mqtt`. Helpers require Bash and Linux shutdown/reboot utilities; the service requires systemd. See [the code map](commented_code_map.md) for every function, shell command, and service directive, and [verification notes](VERIFICATION.md) for testing limits.

## Download the Linux executable

Download the full `mqtt-listener-0.0.15-linux-x86_64.zip` project package or standalone `SnapBeforeWatchTower` executable from [release v0.0.15](https://github.com/D4rk-5ky/mqtt-listener-and-code-executer/releases/tag/v0.0.15). This build is for Linux x86-64 with glibc 2.38 or newer; other platforms should build from source using the instructions below.

The ZIP includes source, configuration examples, service and helper scripts, and `dist/SnapBeforeWatchTower`. It contains no configured private credentials. Extract it and run these safe informational checks from the extracted project directory:

```bash
chmod +x dist/SnapBeforeWatchTower
./dist/SnapBeforeWatchTower --version
./dist/SnapBeforeWatchTower --help
sha256sum -c SHA256SUMS
```

`chmod +x` restores executable permission if your extractor removed it. `--version` and `--help` exit without connecting to MQTT or running commands. `sha256sum -c` verifies the package files against its checksum list. The separately published `SHA256SUMS` asset verifies the downloaded release assets. Checksums detect changes; they are not a publisher signature.

For a standalone download, preserve the filename `SnapBeforeWatchTower` and make it executable. It still needs an external configuration and any helper scripts referenced by that configuration. Follow the account, configuration, and service instructions below before listening; the supplied power-command examples can reboot or shut down the host.

## Install and choose an account

Extract the complete project into a directory accessible to the account that will run it. These examples use `/root/Source/mqtt-listener-and-code-executer`; adjust it consistently in your config and service.

```bash
cd /root/Source/mqtt-listener-and-code-executer
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cp commands-example.txt commands.txt
chmod 600 commands.txt
chmod +x mqtt-listener.py build-pyinstaller.sh scripts/shutdown-delay.sh scripts/shutdown-cancel.sh scripts/reboot-delay.sh scripts/reboot-cancel.sh
```

`cd` selects the extracted directory. Python's `-m venv .venv` creates an isolated environment, and `-m pip install -r requirements.txt` installs the pinned Paho dependency there; `-r` reads the requirements file. `cp` creates your local configuration; edit it before starting. `chmod 600` restricts config read/write access to its owner; it may contain a password. `chmod +x` makes the listener and four helpers executable. The release ZIP records mode `0755` for the listener, build helper, and four runtime helpers; this command restores it if your extraction tool drops Unix permissions.

The four runtime helpers are in the project-root `scripts/` folder. `build-pyinstaller.sh` is a build-only helper and is not used by the listener at runtime. The example configuration uses `/root/Source/mqtt-listener-and-code-executer/scripts/` for their absolute paths. The chosen account needs access to the directory, scripts, and config, including permission to traverse `/root` when using this location. Power commands also require appropriate operating-system privileges. Commands run as the listener's account; it does not grant privileges. Restrict who can publish to its broker topics. There is no application dry-run mode.

## Configuration: all available options

This is a custom line-based format, **not YAML**. Copy [commands-example.txt](commands-example.txt), which contains all supported settings. Put broker settings before `commands:`.

| Setting | Default when absent | Meaning |
| --- | --- | --- |
| `hostname` | `localhost` | MQTT broker hostname or address. |
| `port` | `1883` | Broker port, converted with `int()`. An invalid integer stops startup. |
| `username` | None | Broker username. Authentication is configured only when both credentials are nonempty. |
| `password` | None | Plain-text broker password. If either credential is absent/empty, neither is passed to Paho. |
| `topics` | Empty string | Comma-separated topic filters, trimmed of surrounding spaces. Supply at least one nonempty filter; empty entries are not validated/removed. |
| `online_topic` | Disabled | Optional dedicated publish topic for the plain `online` announcement. Keep it separate from command topics; use a unique topic per listener. |
| `ha_enabled` | `false` | Enable HA MQTT discovery with `true`. Only `true`/`false` are accepted (case-insensitive). Omission leaves the existing listener behavior unchanged. |
| `ha_device_id` | None | Required when enabled. Unique, stable ID per listener: 1–128 ASCII letters, digits, `_` or `-`. Keep it unchanged when renaming the device. |
| `ha_device_name` | `MQTT Command Listener` | Device name shown in HA. Spaces and Unicode are allowed; do not add quotes. |
| `ha_discovery_prefix` | `homeassistant` | Match the discovery prefix configured in HA. Trailing `/` is removed. |
| `ha_command_topic` | First entry in `topics` | Concrete publish topic used by every button. Must be covered by an existing `topics` subscription, including wildcard filters. No new command subscription is added. Set this explicitly if the first filter is a wildcard. |
| `ha_availability_topic` | `mqtt-listener/<ha_device_id>/availability` | Unique retained `online`/`offline` topic for this listener. Must differ from command topics, `online_topic`, and HA's birth topic. |
| `ha_status_topic` | `homeassistant/status` | HA birth/status topic. The listener subscribes at QoS 1. A fresh non-retained online birth message restores discovery when HA starts; a retained online replay delivered immediately after subscription is ignored because reconnect discovery was already published by `on_connect()`. |
| `ha_status_online_payload` | `online` | Exact, nonempty HA birth payload that triggers rediscovery only when the received birth message is non-retained. Other payloads and retained replays on the birth topic are ignored. |
| `ha_discovery_retain` | `true` | Retain discovery definitions at the broker. With `false`, reconnect and fresh non-retained HA birth messages still resend them. Button commands always use `retain=false`. |
| `commands:` | Empty mapping | Begins `payload = shell command` mappings. The first `=` separates the fields; later `=` characters remain in the command. |

Blank lines and whole lines beginning with `#` after trimming are ignored. Inline comments are **not** supported. Keys, values, command names, and commands have surrounding whitespace stripped. Duplicate keys or command names use the last value. Unknown settings do not add capabilities. Do not quote values as if this were YAML: quote characters become part of the value.

Outside a command mapping, a line ending in `:` is interpreted as a section header, so an empty setting such as `password:` is not stored as an empty value. Omit unused credential lines entirely.

For a first test, use a dedicated broker topic and only a harmless command:

```text
hostname: localhost
port: 1883
topics: mqtt-listener/test-device/commands

commands:
	ping = /usr/bin/printf 'MQTT listener test\n'
```

Omitting credentials works only if the broker allows unauthenticated access. Add both when required. Use trusted, absolute script paths; relative command paths use the listener's working directory. No config option enables TLS, dry-run, command timeouts, completion reporting, retained **command-message** rejection, or topic-specific command maps. The reserved HA birth/status topic is the exception: retained birth replays are ignored to avoid duplicate discovery refreshes. Keepalive is fixed at 60 seconds; subscriptions use Paho's default QoS of 0. This configuration does not encrypt broker traffic.

## Announce online to Home Assistant

Keep your existing `hostname`, `port`, `username`, `password`, `topics`, and command mappings. Add just this setting **before** `commands:`, choosing a unique status topic for this listener:

```text
online_topic: mqtt-listener/example-device/status
```

After a successful MQTT connection (including reconnection), the listener publishes exactly `online` to this topic using the same client, broker, and credentials. It uses QoS 1 and `retain=False`; no JSON, additional status payload, or second connection is required. The broker account must have permission to publish to this status topic as well as its existing subscription permissions.

An omitted/blank setting disables announcements and preserves old config behavior. A topic containing `+`, `#`, a null character, more than 65535 UTF-8 bytes, or an exact match to a command topic disables announcements with a log message; existing command listening continues. A wildcard command subscription may include the status topic: received messages on that exact reserved topic are ignored before decoding or command lookup. MQTT 3 does not provide the original publisher identity, so this is topic isolation, not sender authentication. An `online` command on any original command topic still works.

The publish is queued without blocking the network callback. A queue error/exception is logged and does not stop command handling. The queued log is not proof Home Assistant received it. The announcement follows connection acceptance and subscription requests; it does not verify subscription acknowledgments or command readiness. QoS 1 can redeliver messages, so make HA actions safe to repeat.

In Home Assistant's automation visual editor:

1. Create or edit an automation and add an **MQTT** trigger (search for MQTT if needed).
2. Set **Topic** to the exact `online_topic`, for example `mqtt-listener/example-device/status`.
3. Set **Payload** to `online`, with no quotes, JSON, or value template.
4. Add the action you want, save/enable the automation, and then restart the listener to test it. Check the automation's traces.

This uses Home Assistant's [MQTT topic/payload trigger](https://www.home-assistant.io/docs/automation/trigger/#mqtt-trigger). HA must be connected and listening when the message arrives. Because the message is not retained, an HA restart will not replay an old “online” event. This connection announcement alone does not provide continuous availability monitoring. The optional button integration below uses a separate retained availability topic and Last Will. There is no heartbeat or command-result sensor.

The command example uses one literal tab before each active mapping. Spaces and tabs are both accepted as indentation.

## Home Assistant device and buttons (optional)

This follows Homelab-Panel's MQTT discovery approach: button entities share a device identifier and device name, their discovery definitions can be retained, and discovery is repeated on MQTT reconnect and fresh non-retained Home Assistant birth messages. Retained `online` birth replays are ignored because reconnect handling already publishes discovery once. It uses HA's existing MQTT integration and the same broker and credentials as the listener. No custom HA integration files or manual entity YAML are needed. See the official [MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery) and [MQTT button](https://www.home-assistant.io/integrations/button.mqtt/) documentation.

1. Configure Home Assistant's MQTT integration to use the same broker, with discovery enabled and a matching discovery prefix.
2. Copy `commands-example.txt` to your private config. The optional HA settings are placed **after MQTT settings and before `commands:`**.
3. Set `ha_enabled: true`, choose a unique stable `ha_device_id`, and enter your desired `ha_device_name`. Adapt the command and availability topics to your installation.
4. Restart the listener. In HA, open **Settings → Devices & services → MQTT** and open the device with your configured name. Its buttons appear as device controls; you can add them to a dashboard. HA may prefix entity display names with the device name outside the device page, and existing user renames can override discovered names.

Minimal harmless test configuration:

```text
hostname: localhost
port: 1883
topics: mqtt-listener/test-device/commands

ha_enabled: true
ha_device_id: test-device
ha_device_name: My Test Server

commands:
    Ping server = /usr/bin/printf 'MQTT listener test\n'
```

This creates device **My Test Server** with button **Ping server**. Pressing it sends plain `Ping server` to the existing command topic; the original exact-match command handler launches the configured right-hand side. The shell command text is never included in discovery. Authentication and broker access requirements are the same as for the existing listener. Every nonempty mapping creates a button, including power commands if you keep them enabled. Empty names or empty shell commands create no button.

`docker start open-webui = docker start open-webui` produces a button named `docker start open-webui`. Case, punctuation, Unicode, and internal spaces remain part of its name and payload. Button IDs use the device ID and SHA-256 of the complete trimmed command name, so reordering commands, changing a shell command, or changing only the device name does not create new entities. Changing a command name or device ID changes its entity identity.

### Discovery, availability, and topic rules

- Discovery topic: `<ha_discovery_prefix>/button/mqtt_listener_<ha_device_id>/<command-name-sha256>/config`. All buttons share the device identifier `mqtt_listener_<ha_device_id>`. This namespace is separate from Homelab-Panel devices.
- Discovery and availability use QoS 1. HA button presses use QoS 0 and are never retained, matching the listener's existing command delivery expectations. The listener's handling of commands sent by other publishers is unchanged.
- A successful MQTT connect/reconnect publishes discovery once and retained `online` availability. A later fresh **non-retained** HA birth payload resends discovery. A retained `online` birth replay received immediately after subscribing is ignored, preventing an unnecessary second discovery snapshot on startup. A retained `offline` Last Will is registered before connecting so broker-detected disconnection makes the buttons unavailable. Availability describes the MQTT connection, not command completion or host health; detection can be delayed by the network/keepalive.
- The original `online_topic` still sends its non-retained connection announcement independently. Give it a different topic from HA availability and HA birth/status.
- A concrete `ha_command_topic` must match an existing command subscription. For example, `topics: servers/#` can be used with `ha_command_topic: servers/test/commands`. Paho's existing topic matcher validates coverage. Avoid overlapping subscriptions, which some brokers can deliver more than once.
- Birth/status, availability, and this device's discovery namespace are reserved before command decoding when HA discovery is enabled. Their messages cannot trigger configured commands even through a broad wildcard subscription. Other command topics keep their existing behavior.
- Invalid HA options or conflicting topics log a reason and disable only the HA feature; existing command listening continues. Use plain unquoted values and whole-line comments. Like all other config options, an empty `key:` is interpreted as a section header; omit optional settings to use defaults.
- The broker account needs permission to publish discovery and availability, subscribe to the HA birth topic, and keep its existing command subscriptions. HA needs permission to read discovery/availability and publish to the chosen command topic.

### Changing or removing buttons

Restart the listener after editing config. Existing discovery topics are updated for unchanged command names. Like Homelab-Panel, this listener does not keep a historical list for automatic deletion of removed or renamed buttons. Retained definitions can leave old entities visible, and setting `ha_enabled: false` stops discovery without deleting them.

Remove an obsolete entity by publishing an **empty retained payload to that exact old discovery config topic**, then remove any remaining entity entry in HA if needed. Do this for old topics before changing device IDs or discovery prefixes. Never clear command topics as part of this cleanup. With a local test broker, for example:

```bash
mosquitto_pub -h localhost -p 1883 -t 'homeassistant/button/mqtt_listener_YOUR_DEVICE_ID/OLD_BUTTON_HASH/config' -r -n
```

Replace the placeholders with the old ID and the SHA-256 hex digest of the old trimmed button name in UTF-8, or copy the exact old config topic from your MQTT client. `-h`/`-p` select the broker, `-t` selects only that discovery topic, `-r` marks the empty update retained, and `-n` sends an empty payload. Adapt broker credentials in your MQTT client. Changing a label alone does not remove a previously retained definition.

## Commands containing spaces

Under `commands:`, the entire left side of the first `=` is the MQTT payload to match; the entire right side is the shell command to launch. Spaces inside either side are preserved. For example:

```text
commands:
    docker start open-webui = docker start open-webui
```

Publish exactly `docker start open-webui` on a configured command topic. Do not include the `=` or the right side in the MQTT message. Do not surround the payload in quote characters in an MQTT dashboard field. In a shell, quote the publisher argument so the shell passes it as one value:

```bash
mosquitto_pub -h localhost -p 1883 -t mqtt-listener/example-device/commands -m 'docker start open-webui'
```

Publisher flags: `-h` selects the broker, `-p` its port, `-t` the topic, and `-m` the complete payload. Adapt the broker/topic and authentication to your config. This example starts a real container when that mapping is enabled. Docker must be installed, the container must exist, and the listener account must have access to Docker. `docker start` starts an existing stopped container; `open-webui` is its name.

You can instead choose a short payload alias, such as `start_webui = docker start open-webui`, and publish `start_webui`. Both forms use the same exact-match lookup. Matching is case-sensitive; internal double spaces differ from single spaces. Surrounding whitespace is trimmed. Unknown, partial, or appended payloads are ignored.

Quote individual shell arguments or executable paths containing spaces on the right side, for example `run tool = "/opt/my tools/runner" --label="A B"`. Do not quote the whole right side as one executable name. Shell operators and later `=` characters are preserved. A command ending in `:` is also preserved as a mapping. The first `=` is always the delimiter, so the payload name cannot contain `=`. Only trusted configured shell text is executed; incoming text selects a mapping.

## CLI: all flags

```bash
.venv/bin/python mqtt-listener.py --help
.venv/bin/python mqtt-listener.py --version
.venv/bin/python mqtt-listener.py --config /root/Source/mqtt-listener-and-code-executer/commands.txt
```

| Flag | Value / required | Purpose and example |
| --- | --- | --- |
| `-h`, `--help` | No value; optional | Print usage and exit without reading config or connecting. Example: `mqtt-listener.py -h`. Paho must still be installed because it is imported first. |
| `--version` | No value; optional | Print the application name and version from `VERSION`, then exit without reading config or connecting. Paho must be installed. |
| `-c`, `--config` | File path; required to listen | Read this file. Example: `mqtt-listener.py -c /root/Source/mqtt-listener-and-code-executer/commands.txt`. Relative paths use the current working directory. There is no default config file. |

For direct execution, activate the virtual environment so the existing `#!/usr/bin/env python3` header selects Python with Paho installed:

```bash
. .venv/bin/activate
./mqtt-listener.py --help
./mqtt-listener.py --config /root/Source/mqtt-listener-and-code-executer/commands.txt
```

The shell's `. .venv/bin/activate` loads the environment into the current shell; `./` selects the script in the current directory. If execution is denied after extraction, restore permissions with the installation command above. A filesystem mounted with execution disabled also prevents direct execution; use the explicit interpreter commands above or an executable filesystem. Explicit `.venv/bin/python` invocation does not require activation. These are the only application flags. `--help` and `--version` do not require `--config`; there is no `--dry-run`. Keep [VERSION](VERSION) beside the source script: it is the single source of the application version and is required at startup. It is included inside standalone builds. Python's `-u`, used in the service, makes stdout/stderr unbuffered for prompt logs; it is an interpreter flag. Missing/unknown arguments produce argparse errors. Missing/unreadable config, an invalid port, or initial connection failure can stop the application. Ctrl+C stops a foreground listener but does not reliably cancel previously launched commands.

## Test a harmless message

Start the listener with the test-only config above, then use an MQTT client such as `mosquitto_pub`:

```bash
mosquitto_pub -h localhost -p 1883 -t mqtt-listener/test-device/commands -m ping
```

Here `-h` means broker host, `-p` broker port, `-t` publish topic, and `-m` text payload. These are publisher flags, not listener flags. This example requires a local broker permitting this unauthenticated test; configure authentication in your MQTT client otherwise. Do not retain action messages. Expect a matching log entry and harmless output. There is no result acknowledgment from the listener.

## Included power helpers

| Example payload | Helper | Behavior |
| --- | --- | --- |
| `shutdown_delay` | `scripts/shutdown-delay.sh` | Starts a background subshell: wait 60 seconds, then `shutdown -P now`; records its PID in `/tmp/shutdown.pid`. |
| `shutdown_cancel` | `scripts/shutdown-cancel.sh` | If the PID file exists, attempts to kill that PID; removes the file only if killing succeeds. |
| `reboot_delay` | `scripts/reboot-delay.sh` | Starts a background subshell: wait 60 seconds, then `reboot`; records its PID in `/tmp/reboot.pid`. |
| `reboot_cancel` | `scripts/reboot-cancel.sh` | Attempts the same recorded-PID cancellation for reboot. |

Repeated starts overwrite the PID file and can leave earlier timers running. Cancellation attempts only the recorded PID; it is not verified process-tree cancellation or a guarantee against shutdown/reboot. PID files can be stale and PIDs can be reused; these scripts do not validate ownership. Test on a disposable Linux host before relying on cancellation. The code map explains every shell operation.

## systemd service

The supplied [mqtt-listener.service](mqtt-listener.service) uses `/root/Source/mqtt-listener-and-code-executer/` as its working directory, with `mqtt-listener.py` and `commands.txt` in that directory. Before installing it, replace the placeholder account and select the Python interpreter containing Paho. For the virtual environment installed above, use:

```ini
User=your_username
WorkingDirectory=/root/Source/mqtt-listener-and-code-executer/
ExecStart=/root/Source/mqtt-listener-and-code-executer/.venv/bin/python -u /root/Source/mqtt-listener-and-code-executer/mqtt-listener.py -c /root/Source/mqtt-listener-and-code-executer/commands.txt
```

Replace `your_username` with your chosen account. The packaged unit uses `/usr/bin/python3` and the requested project paths; its placeholder account must be changed to an account that can access this location. When using a virtual environment, select its Python interpreter.

The unit uses `Type=simple`, orders startup after `network.target`, sets `TimeoutStartSec=180`, runs `/bin/sleep 60` before every start, and uses `Restart=always`. `network.target` does not guarantee broker reachability. `WantedBy=multi-user.target` enables normal boot startup. See the code map for all directives.

After adapting and safely testing the unit/config:

```bash
sudo cp mqtt-listener.service /etc/systemd/system/mqtt-listener.service
sudo systemctl daemon-reload
sudo systemctl enable --now mqtt-listener.service
sudo systemctl status mqtt-listener.service
sudo journalctl -u mqtt-listener.service -f
```

`sudo cp` installs the unit with administrator privileges. `daemon-reload` makes systemd reread unit definitions. `enable --now` enables boot startup **and immediately starts** the listener. `status` displays service state. `journalctl -u` selects the unit and `-f` follows new logs until Ctrl+C.

After config changes, use `sudo systemctl restart mqtt-listener.service` (including its 60-second pre-start delay). After unit changes, run `daemon-reload` before restarting. `sudo systemctl stop mqtt-listener.service` stops it; `sudo systemctl disable mqtt-listener.service` disables future boot startup. Do not rely on stopping the listener to cancel a scheduled power operation.

## Operational limits

- Retained/repeated messages are processed normally. Reconnection/resubscription can trigger actions again. Use dedicated topics, controlled publishers, and no retained action payloads.
- Every match starts a new shell process; jobs can overlap without locking, limits, or deduplication. Configured shell text can perform any operation the account is allowed to perform.
- Invalid UTF-8 can raise from the callback. The application does not comprehensively handle connection/subscription errors.
- Config reload requires restart. Logs can include payloads and configured command text; avoid embedding secrets and restrict log access.
- `.gitignore` excludes local `commands*` files while explicitly keeping `commands-example.txt`. Generated PyInstaller state lives under the dedicated `.pyinstaller-build/` directory and is ignored; generated `dist/` output is ignored as well. Legacy `.build-venv/` and `build/` paths remain ignored so stale output from older releases cannot be committed accidentally. Python cache files are also ignored. Review additional local secret/editor rules before committing a deployment.

## Build a standalone executable with PyInstaller

Build on the target operating system and CPU architecture. For the supplied Linux systemd service and power helpers, build on compatible Linux; a Windows executable cannot run that Linux service. A PyInstaller one-file executable contains the Python interpreter and required Python modules, so the target does not need a separate Python/Paho installation.

The preferred Linux build path is the included script:

```bash
./build-pyinstaller.sh
```

The script can be launched from any working directory. It resolves the project directory, creates/reuses `.pyinstaller-build/venv`, installs the pinned runtime and build requirements from `requirements-build.txt`, removes previous `.pyinstaller-build/work/` and `dist/` output, recreates an empty `dist/`, runs PyInstaller with explicit project-local work/output paths, creates `dist/README.md`, verifies the final two-file layout, and performs bundled `--version` and `--help` checks. Set `PYTHON_BIN` only when you intentionally want a different Python command, for example `PYTHON_BIN=python3.13 ./build-pyinstaller.sh`.

The build script enforces this final layout:

```text
dist/
├── SnapBeforeWatchTower
└── README.md
```

`dist/` must contain **exactly two files**: the `SnapBeforeWatchTower` executable and `README.md`. The wrapper creates the README after PyInstaller finishes and fails if any other file or directory appears there. PyInstaller work files remain outside `dist/` under `.pyinstaller-build/work/`, and the isolated builder environment remains under `.pyinstaller-build/venv/`. Both `.pyinstaller-build/` and `dist/` are gitignored.

Run the built executable with:

```bash
./dist/SnapBeforeWatchTower --help
./dist/SnapBeforeWatchTower --version
./dist/SnapBeforeWatchTower --config /root/Source/mqtt-listener-and-code-executer/commands.txt
```

For a manual Linux build, the wrapper's essential build steps are:

```bash
mkdir -p .pyinstaller-build
python3 -m venv .pyinstaller-build/venv
.pyinstaller-build/venv/bin/python -m pip install -r requirements-build.txt
rm -rf .pyinstaller-build/work dist
mkdir -p .pyinstaller-build/work dist
.pyinstaller-build/venv/bin/python -m PyInstaller --clean --noconfirm \
  --distpath "$PWD/dist" --workpath "$PWD/.pyinstaller-build/work" mqtt-listener.spec
```

The wrapper adds checks around those commands, writes `dist/README.md`, and accepts the build only when `dist/SnapBeforeWatchTower` is executable and the top level of `dist/` contains exactly those two files and nothing else.

On Windows, create a build environment, install `requirements-build.txt`, and run the same `mqtt-listener.spec` with PyInstaller. The one-file spec produces `dist\SnapBeforeWatchTower.exe`; the supplied Bash wrapper and its exact Linux path/permission checks are Linux/Unix-only.

`-m venv` creates the build environment; `-m pip install -r` reads the pinned build dependencies, including the runtime requirements. `-m PyInstaller` runs the builder. `--clean` clears PyInstaller caches before building; `--noconfirm` permits replacement of build output without asking; `--distpath` and `--workpath` keep final output and temporary build work in explicitly separated directories. The spec collects the full `paho.mqtt` package, bundles `VERSION`, enables unbuffered output for service logs, and embeds the analyzed binaries/data into the single executable. It intentionally does not embed credentials, `commands.txt`, or user-selected external command scripts.

A one-file PyInstaller executable extracts its embedded runtime to a temporary directory while it is running; that runtime extraction is managed by PyInstaller and does not add companion files to the project's `dist/` directory. The only non-executable file deliberately placed in `dist/` by the build wrapper is its generated `README.md`. Bash, systemd, shutdown/reboot utilities, permissions, and other programs invoked by your configured commands are operating-system dependencies and are not supplied by PyInstaller.

To use the Linux executable with the supplied service, keep its other settings and set the adapted `ExecStart` to:

```ini
ExecStart=/root/Source/mqtt-listener-and-code-executer/dist/SnapBeforeWatchTower -c /root/Source/mqtt-listener-and-code-executer/commands.txt
```

The packaged service still launches the Python source by default; change `ExecStart` only when intentionally deploying the PyInstaller executable. Do not add Python's `-u` flag to the executable; the spec already enables unbuffered output.

## Offline checks

```bash
python3 -B -m unittest discover -s tests -v
sha256sum -c manifest.sha256
python3 -B mqtt-listener.py --help
python3 -B mqtt-listener.py --version
```

`-B` suppresses normal bytecode-cache creation. `-m unittest` invokes the test runner; `discover -s tests` selects the test directory and `-v` prints individual results. Tests mock MQTT and process launches: they never connect to a broker or execute configured commands. `sha256sum -c` verifies every file listed in the release manifest; on macOS use `shasum -a 256 -c manifest.sha256`. The direct help/version commands require the pinned Paho dependency because the listener imports it before argument parsing, but neither command reads your config or connects to a broker. Checksums validate release contents, not publisher identity. See [VERIFICATION.md](VERIFICATION.md) for release checks and untested deployment behavior.

## License

The original archive supplies no license file. No license is implied by this documentation.
