# Neighborhood Health Planner · ARA 6071

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6071/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6071/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Neighborhood Health Planner logo">

**Map of health posts, pharmacies and hospitals.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Map of health posts, pharmacies and hospitals. The demo is offline and deterministic: same input, same output, every time.

- Pin the places you actually use: your health post, the pharmacy that opens late, the hospital entrance you know — a personal map beats a generic list in a hurry.
- Note opening hours and the bus that gets you there while you are calm; in an emergency, call the emergency services first, map later.
- Progress is information, not pressure: a slower week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60710> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Places to map (health posts, pharmacies, hospitals)** = `48.0`
- **Already mapped** = `18.0`
- **New places mapped per week** = `3.0`
- **Weeks of mapping** = `6.0`

Outputs:

- **Still to map**: `30.0`
- **Needed per week**: `5.0`
- **Projected mapped**: `36.0`
- **Progress so far (%)**: `37.5`

```console
$ ./bin/ara6071 demo
Neighborhood Health Planner
{"agent": "ara6071", "name": "Neighborhood Health Planner", "inputs": [48.0, 18.0, 3.0, 6.0], "result": [30.0, 5.0, 36.0, 37.5]}
$ ./bin/ara6071 calculate 48.0 18.0 3.0 6.0 1
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6071","port":60710}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers. Unknown routes answer JSON 404, wrong methods on known routes JSON 405, invalid input JSON 400.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first organizer: no accounts, no tracking, and no health data leaves this device. It does not replace a health professional or emergency services and gives no personalized medical recommendation. In an emergency, call the emergency services. Note opening hours and the bus that gets you there while you are calm; in an emergency, call the emergency services first, map later.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, variant factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
