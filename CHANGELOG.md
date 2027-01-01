# Changelog

## Unreleased

- **Commands refused by the panel now show as errors in Home Assistant.** Buttons,
  switches, arm/disarm and the domain services wait up to 2 s for the panel's
  reply and fail with its message (e.g. `ERROR: 3 NO_ACCESS`) instead of looking
  successful. Asking for a state that is already set is not an error.
- `BLOCKED_ACCESS` has its own log message instead of the misleading collision hint.
- **Fixed entities stuck `unavailable` after an options change.** The update sent
  while the integration was unloading could create entities bound to the stopped
  client; they stayed unavailable until a Home Assistant restart and blocked the
  working ones ("does not generate unique IDs ... already exists").
- Fixed an uncaught `TypeError` in the reader thread when the serial port is
  closed during a read.

## 0.3.4

- **Fixed a 15-70 ms "armed" flash on disarm from an entry delay.** The panel
  sends `ENTRY n OFF` and only one serial line later the final `STATE n READY`;
  the state published in between showed the section as plain armed and could
  fire armed-state automations. An update caused only by a delay flag clearing
  on a still-armed, non-alarming section is now held briefly (300 ms) and the
  following state line publishes the final state directly. Alarm transitions
  (`triggered`) are never held.
- Rejected-command log lines now include which command was sent last and how
  long before the ERROR arrived, so collisions on the half-duplex pair and
  permission problems can be told apart without debug logging.

## 0.3.3

- Dropped the `pyserial` requirement from the manifest: Home Assistant 2026.11
  ships pyserial as a core dependency and the hassfest validation now rejects
  custom integrations that list core dependencies themselves. Minimum Home
  Assistant version is therefore 2026.11.0 — installations on older versions
  keep working on 0.3.2, which still installs pyserial on its own.

## 0.3.2

- Removed an obsolete installation screenshot left over from the original
  prototype repository; full repository sweep found no other leftovers
  (no dead imports, translation keys in parity across languages).

## 0.3.1

Review fixes from the HACS default-store submission:

- The uploaded F-Link export is now opened and read in an executor thread
  instead of the event loop (relevant on slow storage such as SD cards).
- The installation screenshot moved out of `custom_components/` to `docs/`
  so it is no longer installed on every system.

## 0.3.0

- **F-Link CSV/TXT import** — a new "Import from F-Link" step in the integration
  options. Upload the Sections / PG outputs / Devices page exports (any order —
  the file type is detected from the header, Czech and English exports and
  Windows-1250/UTF-8/UTF-16 encodings supported) and the entities get their real
  names. Manual renames in HA stay on top. The PG export can also configure the
  integration: the Function column sets the impulse-PG (button) list and hides
  unused outputs (Function = Off).
- Options steps reorganised into a menu (filters & permissions / F-Link import);
  editing one step no longer discards options managed by the other.

## 0.2.0

- **Impulse PG buttons** — PGs configured as impulse in F-Link can be listed in the
  integration options and become stateless `button` entities (press = PGON) instead
  of switches.
- **Device triggers** — intruder / fire / panic / any alarm (optionally filtered to
  a section) can now be picked directly in the UI automation editor.
- `CHANGELOG.md` added.

## 0.1.2

First public release (HACS default-store submission).

- Alarm control panel per section (SET / SETP / UNSET) with entry/exit delay and
  triggered states.
- Switch per PG output (instant push updates), diagnostic sensor per section.
- Peripheral (detector) binary sensors decoded from PRFSTATE — informational only
  (the panel broadcasts detector states only every ~10 s); route detectors through
  PG outputs for automations.
- Options: entity visibility filters, control permissions mirroring F-Link code
  rights, range input (e.g. `8-20`).
- Reconfigure flow, `ja_rs485_alarm` events, bus connection sensor, diagnostics
  download (access code redacted).
- Robust threaded serial client: automatic reconnect with backoff,
  half-duplex-aware query spacing, full state resync every 5 minutes.
- Brand icon/logo served locally by Home Assistant 2026.3+.

## 0.1.1

Internal pre-release: full rewrite of the original prototype — working JA-121T
protocol (access-code prefixed commands, STATE/PG/PRFSTATE/flag parsing), fixed
integration setup, config flow with connection validation.
