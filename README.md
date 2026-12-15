# FrostFlow

A cold-chain delivery and quality investigation demonstration for DTU **02268 — Process-oriented and Event-driven Software Systems**, Group 12.

FrostFlow follows chilled goods from warehouse preparation through transport, receiving and quality investigation. Vehicle movement, container readings and physical actions are simulated. Temperature thresholds are demonstration assessment triggers, not validated food-safety limits.

## Implemented processes

| Process | Engine | Owner |
| --- | --- | --- |
| P1 — Shipment preparation | Camunda / Zeebe | Ashvanth |
| P2 — Transport and delivery | Camunda / Zeebe | Rahul |
| P3 — Receiving and stock admission | Camunda / Zeebe | Arunima Garg |
| P4 — Quality investigation | DCR | Abid |
| P5 — Corrective fulfilment | Camunda / Zeebe | Daniel |
| P6 - Supplier claims | Camunda / Zeebe | Sai Shashank Maktala |

P1 reserves stock and dispatches shipments. P2 tracks transport and releases the vehicle after physical receipt. P3 inspects goods and admits them into separate receiving inventory. Transport or monitoring risks place goods on hold; P4 investigates and decides release, replacement or return before admission can proceed.

Siddhi evaluates transport and container telemetry. Optional TomTom traffic ETAs and Open-Meteo current conditions provide external context. P4 uses a local DCR engine by default; dcrgraphs.net repository mode is also supported.

P5 consumes applied P4 replacement/return decisions, books original-goods collection and reuses P1–P3 for linked replacements. Replacement success requires collection and stock admission of the new goods; rejection/cancellation produces a failed outcome. P6 records claimable loss and tracks supplier claims through settlement or rejection. Automatic cooling/recovery integration and an external physical simulator remain future work.

## Run locally

Prerequisites: Docker Desktop with Compose; Python 3.12 for tests. No API keys are needed for the default demonstration. Inspect existing stacks first: run one stack at a time and preserve each registry with its matching engine data. See the [run guide](docs/RUNNING.md) before changing datasets or resuming a verification stack.

From the repository root:

```bash
docker compose up --build -d --wait --wait-timeout 180
curl http://localhost:5001/health
python3 tools/demo.py
```

Wait for health status `ready`. The API is at `http://localhost:5001`; Operate is at `http://localhost:8081` (local development login: `demo` / `demo`). Stop with `docker compose stop` to preserve data.

A fresh dataset has five products, 20 crates each, two vehicles and three recipients. Each shipment contains one product and batch. The [run guide](docs/RUNNING.md) covers the catalogue, demonstration sequence, configuration and recovery.

## Repository and documentation

- `bpmn/`, `dcr/` — executable process models and PDF exports.
- `deployer/`, `siddhi-apps/` — application, workers and telemetry rules.
- `stage_tests/`, `compliance/` — checks, compliance rules and recorded evidence.
