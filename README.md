# Industrial IoT Sentinel

**Track who is on board, enforce zone access, and validate industrial sensor data.**

[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Watch_the_demo-0969DA?style=for-the-badge)](https://brunnojob.github.io/industrial-iot-sentinel/)
[![Run locally](https://img.shields.io/badge/Quickstart-Run_locally-0969DA?style=for-the-badge)](#run)
[![GitHub stars](https://img.shields.io/github/stars/brunnojob/industrial-iot-sentinel?style=for-the-badge&color=0969da)](https://github.com/brunnojob/industrial-iot-sentinel/stargazers)

## What it solves

Badge events can be retried, processes can restart, and sensor feeds can arrive late or out of order. Sentinel models vessel occupancy from movement events, checks crew roles and capacity before admitting entries, and stores accepted movements in SQLite so occupancy can be recovered after a restart. The Python sensor service converts raw readings to engineering units and checks quality, freshness, and sequence order.

| Operational problem | Sentinel behavior |
| --- | --- |
| A crew member enters a restricted or full zone | Checks role permissions and vessel and zone capacity before recording the movement. |
| The same input arrives again | Recognizes equivalent event IDs and preserves the original counts. |
| A process restarts | Reconstructs occupancy from committed movements in the SQLite journal. |
| A sensor sends invalid or stale data | Rejects the reading and tracks missing sequence numbers per sensor. |

## Watch it run

These animations summarize output from the real Python CLI using a fictional vessel and roster.

### Track onboard occupancy

![CLI output showing a crew embarkation, a supervisor boarding, and the crew disembarking](docs/occupancy.gif)

### Replay events and recover from SQLite

![CLI output showing duplicate acknowledgements, denied bridge access, and a recovered snapshot](docs/replay.gif)

## Run

Requires Python 3.11 or newer. Clone the repository and run the sample from its root.

```sh
git clone https://github.com/brunnojob/industrial-iot-sentinel.git
cd industrial-iot-sentinel
python events.py examples/vessel.json --database .local/twin.db --atomic-batch --ack-jsonl < examples/movements.jsonl
```

## Behavior

`DurableTwin` refreshes its occupancy from the append-only SQLite journal inside each transaction. Separate instances opening the same database observe committed movements before enforcing capacity. Failed transitions preserve the prior state. A configuration fingerprint prevents silent changes to vessel policies in an existing database.

`submit_many` accepts 1 to 1000 events and commits the entire batch together. Replaying an identifier with an equivalent event returns a duplicate result; changing that event is rejected. Movement timestamps must be finite, nonnegative and nondecreasing for each person. Use the context manager or `close()` to release a journal connection.

The journal is append-only. Do not edit or delete stored movements or share the database across machines through a network filesystem. Read occupancy through `snapshot()`; direct access to `twin` reflects only the last state loaded by that instance.

## JSONL processing

```sh
python events.py examples/vessel.json --database .local/twin.db --atomic-batch --ack-jsonl < examples/movements.jsonl
```

By default, each input event commits separately and the final snapshot is written to stdout. On a later failure, earlier events remain committed. `--atomic-batch` buffers up to 1000 movements, validates all of them and commits them together. `--ack-jsonl` emits movement acknowledgements after commit, followed by a snapshot envelope. Replaying the example file is safe.

Errors go to stderr with exit status 2. Parse failures identify the input line. Input records are limited to 8192 UTF-8 bytes, duplicate JSON fields are rejected, and configuration files are limited to 1 MiB. The accepted fields are `eventId`, `personId`, `direction`, `timestamp` and optional `zoneId`. `zoneId` is required when embarking; disembarking without a zone finds the person's current location. The example roster is fictional test data.

## Telemetry integrity

`SensorService` validates calibrated ranges, quality, freshness, ordered sequence numbers and nondecreasing timestamps per sensor. Scaling handles extreme finite endpoints without overflowing intermediate arithmetic. Concurrent duplicate readings cannot advance sensor state twice. `diagnostics()` returns an independent snapshot with the latest sequence, timestamp and missing-sequence count. Sequence numbers do not reset automatically on device restart; explicitly establish a new service/session when a device's sequence resets.

## Optional report archive

To export a single snapshot to `result.json`, run `python events.py examples/vessel.json --database .local/twin.db < examples/movements.jsonl > result.json`. Then run `python cloud/sync.py enqueue result.json --project industrial-iot-sentinel` and `python cloud/sync.py sync`. Synchronization requires `BRUNNODEV_ACCESS_TOKEN` and the external operations API; the local outbox retains unacknowledged reports.

## License

Original source and documentation are MIT licensed; see [LICENSE](LICENSE). Third-party dependencies and media retain their respective terms. Maintained by [Brunno Dev](https://brunnodev.store).

## Contribute

Run `python -m unittest discover` and `python -m unittest discover -s cloud` before submitting a change. Open an [issue](https://github.com/brunnojob/industrial-iot-sentinel/issues) to report a bug or share a reproducible vessel or sensor scenario.

## Execution proof

[![Executable proof](https://github.com/brunnojob/industrial-iot-sentinel/actions/workflows/proof.yml/badge.svg)](https://github.com/brunnojob/industrial-iot-sentinel/actions/workflows/proof.yml)

![Recorded program execution](docs/proof/execution.svg)

[Execution evidence site](https://brunnojob.github.io/devstart-lab/proofs/industrial-iot-sentinel/) · [Verified run](https://github.com/brunnojob/industrial-iot-sentinel/actions/runs/38017991930) · [Execution report](docs/proof/evidence.json)

Run `python .proof/record.py` after installing the prerequisites above. The scenarios execute repository code and verify exit codes and expected output. CI publishes `execution-proof` with the transcript, input fingerprints and source commit. The downloadable report identifies the exact tested version; the workflow badge tracks the latest run.


CI verifies Python 3.11, 3.12 and 3.13. The executable proof includes the documented JSONL command, recovery scenario, full unit suite and cloud outbox suite, with source and input fingerprints.
