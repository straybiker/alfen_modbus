# CLAUDE.md

Instructions for AI coding agents that work in this repository. For features, sensors, installation and configuration, see [README.md](README.md). This file holds only what is easy to get wrong.

## What this is

A HACS custom integration for Home Assistant. It reads and controls Alfen Eve NG9xx EV chargers over Modbus TCP.

- Integration: `custom_components/alfen_modbus/`. `AlfenModbusHub` in `__init__.py` does all Modbus I/O. The platforms (`sensor`, `binary_sensor`, `number`, `select`, `switch`) read `hub.data` and write through the hub. No platform opens its own Modbus connection.
- Register tables and lookup maps: `const.py`.
- Simulator and tests: `simulator/`.
- EVCC guide: `docs/evcc.md`.

## Tests and lint

There is no pytest. The tests are plain scripts. Each script starts its own simulator.

```bash
python simulator/test_hub_polling.py      # hub against the simulator, HA stubbed (ports 5021, 5022)
python simulator/test_sensor_classes.py   # all entities against the real homeassistant package (port 5023)
uv tool run ruff@0.17.1 check .
```

- `test_sensor_classes.py` needs the `homeassistant` package installed. `test_hub_polling.py` needs only pymodbus, voluptuous and python-dateutil.
- `simulator.py` fails at startup on newer pymodbus (seen on 3.15). `simulator/requirements.txt` pins it to `<3.12` on purpose. To test the hub with a newer pymodbus, run the simulator in a second venv and set `ALFEN_SIM_PYTHON` to that interpreter. CI does this.
- CI (`.github/workflows/main.yml`) runs both tests for the minimum Home Assistant and a recent one, each with the pymodbus version that Home Assistant core pins. It also runs hassfest and the HACS action. `lint.yml` runs ruff.
- `test_real_alfen.py` and `measure_live_rate.py` read a real charger. They take the host from `simulator/local_config.py`. That file is gitignored and holds a real IP: never commit it and never copy its values.
- `address_test.py` and `debug_*.py` are debug scripts, not tests.

## Dependencies

Home Assistant core pins one exact pymodbus version. A custom integration that requires a different version fails to install.

- `manifest.json` requires `pymodbus>=3.11.2`. That lower bound must not be above the pin of the minimum Home Assistant in `hacs.json` (2025.10.0 pins 3.11.2).
- Do not add an upper bound. Newer Home Assistant releases pin newer pymodbus versions.
- To raise the minimum Home Assistant, change `hacs.json`, the README requirement and the CI matrix together.
- List every package that the integration imports in the manifest `requirements`, unless Home Assistant core itself imports it. A package that arrives only through another dependency can disappear in a later Home Assistant release.

## Do not break existing installations

- Unique IDs are `<hub name>_<key>`. The keys are the `hub.data` keys in `const.py` and `__init__.py`. If you rename a key, users lose the entity and its history.
- The misspelled `apparant` in the apparent power and energy keys is intentional. Those are the original unique IDs, restored in v1.2.0.
- Entity names come from `translation_key`. Add each new key to `strings.json` and to all files in `translations/`. `test_sensor_classes.py` fails when a key has no name in `strings.json`; it does not check `translations/`.
- Changing a unit or a state class changes long-term statistics for users. Treat it as a breaking change and list it in the changelog.

## Behaviour that looks wrong but is intended

- A charging session ends only at Mode 3 state `A` (no car). States `E` and `F` neither start nor end a session, because Alfen reports `E` for a few seconds at the end of a charge.
- There are two polling intervals. The measurement interval reads power, current, voltage and state. The scan interval reads totals and station data. The measurement interval is capped at the scan interval.
- The integration is config-entry only. YAML configuration is not supported.
- In the simulator, register N is stored at `block[N-1]`, because `ModbusDeviceContext` adds 1 to read addresses.

## Manifest

hassfest wants `domain` and `name` first, then the other keys in alphabetical order. Keep that order when you add a key.

## Fork and upstream

This repository is a fork.

- `origin` is `straybiker/alfen_modbus`. `upstream` is `ThaStealth/alfen_modbus`, and pushing to it is disabled.
- These items belong to the fork and must not go upstream: the manifest version, the `documentation` and `issue_tracker` URLs, the README badges, and the removal of the release drafter.
- To sync, merge `upstream/main` on a `sync/upstream-main` branch, keep the fork-only items, run the tests, and open a pull request.
- To contribute back, build a clean branch on top of `upstream/main` that has only the functional changes.

## Releases

1. Make a `release/vX.Y.Z` branch from `main`.
2. Set `version` in `manifest.json`. Add a `### vX.Y.Z` entry to the README changelog. For a pre-release, use version `X.Y.Z-beta.N` and the heading `### vX.Y.Z (beta)`.
3. Commit as `Release X.Y.Z`, add an annotated tag `vX.Y.Z` on that commit, and push the branch and the tag.
4. Run `gh release create vX.Y.Z --verify-tag`. Add `--prerelease` for a beta. The release notes give HACS install steps, what changed, breaking changes and what to test.
5. Open a pull request to `main`. Merge it with a merge commit, not a squash, so that the tag stays on `main`.

HACS refreshes custom repositories about every 48 hours. To see a new release at once, select **⋮ → Update information** in HACS.

## Conventions

- Use pull requests to `main`. Do not push to `main` directly.
- Comments say why, not what changed or when. Git holds the history.
- Write the README and release notes in short, plain sentences.
