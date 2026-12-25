# Gentle Planner for Grieving a Pet · ARA 4185

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4185/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4185/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Gentle Planner for Grieving a Pet logo">

**Gentle local planner for grieving a pet with routine, tasks, deadlines and on-device reminders — at your own pace, with no deadline for grief.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Gentle local planner for grieving a pet with routine, tasks, deadlines and on-device reminders — at your own pace, with no deadline for grief. The demo is offline and deterministic: same input, same output, every time.

- A plan with a deadline becomes a weekly number: what remains divided by the weeks left. Adjust the pace, not the pet.
- There is no deadline for grief and this gentle organizer is not therapy. If the pain feels unbearable or unsafe, please reach out to a trusted person or a mental-health professional.
- Progress is information, not pressure: a slower week is data for the plan, never a failure of care.
- Everything stays on this device: export a local JSON backup you control; nothing about your pet or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:41850> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned gentle remembrance steps** = `10.0`
- **Already done** = `1.0`
- **Done per week** = `1.0`
- **Weeks in the plan** = `8.0`

Outputs:

- **Still to do**: `9.0`
- **Needed per week**: `1.12`
- **Projected by the deadline**: `9.0`
- **Progress so far (%)**: `10.0`

```console
$ ./bin/ara4185 demo
Gentle Planner for Grieving a Pet
{"agent": "ara4185", "name": "Gentle Planner for Grieving a Pet", "inputs": [10.0, 1.0, 1.0, 8.0], "result": [9.0, 1.12, 9.0, 10.0]}
$ ./bin/ara4185 calculate 10.0 1.0 1.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4185","port":41850}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Data about your pet and about you never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: it does not replace a veterinarian and gives no diagnosis or treatment. Health decisions belong with your vet; in an emergency, seek veterinary care immediately. There is no deadline for grief and this gentle organizer is not therapy. If the pain feels unbearable or unsafe, please reach out to a trusted person or a mental-health professional.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (41xx · Pets, Domestic Animals & Animal Care).
