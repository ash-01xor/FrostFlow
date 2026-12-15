# Running FrostFlow

This guide covers the demonstration dataset, terminal controls and P1-P6 demonstration paths. Vehicle movement, container readings, loading, receipt, collection and supplier responses are simulated. Temperature thresholds are demonstration assessment triggers, not validated food-safety limits.

## Start the application

Requirements: Docker Desktop with Compose, Python 3.12 for the terminal menu, and an internet connection to download container images. The default demonstration needs no API keys. Commands below use a POSIX shell (macOS, Linux or Windows Git Bash); run them from the project root.

Start Docker Desktop. Check for an existing FrostFlow stack before starting another:

```bash
docker compose ls
docker compose up --build -d --wait --wait-timeout 180
curl -s http://localhost:5001/health
```

Wait for `status: ready` and `stage: 3`. Startup deploys the five BPMN processes (P1, P2, P3, P5 and P6); P4 uses the DCR graph. If startup times out, inspect the logs under [Troubleshooting](#troubleshooting).

| Interface | Address | Access |
| --- | --- | --- |
| Application API | http://localhost:5001 | Local demo API |
| Camunda Operate | http://localhost:8081 | Username `demo`, password `demo` |

Open the terminal controls in a second terminal:

```bash
python3 tools/demo.py
```

The menu uses the Python standard library; no Python package installation is needed for it. To check readiness and warehouse inventory without creating shipments:

```bash
python3 tools/demo.py --check
```

## Demonstration dataset

A fresh dataset contains the following [catalogue](../deployer/catalog.json):

| Product choice | Product ID | Product / retail pack | Batch ID | Initial stock |
| --- | --- | --- | --- | --- |
| 1 | PRD-001 | Fresh milk / 1 litre carton | DEMO-MILK-001 | 20 crates |
| 2 | PRD-002 | Plain yoghurt / 500 gram tub | DEMO-YOGHURT-001 | 20 crates |
| 3 | PRD-003 | Fresh cheese / 250 gram sealed pack | DEMO-CHEESE-001 | 20 crates |
| 4 | PRD-004 | Raw chicken breast / 500 gram sealed pack | DEMO-CHICKEN-001 | 20 crates |
| 5 | PRD-005 | Prepared salad / 250 gram sealed bag | DEMO-SALAD-001 | 20 crates |

Each crate contains 12 retail packs: 100 crates and 1,200 packs in total. There are two vehicles (`V-01`, `V-02`), three recipients (`C-01`, `C-02`, `C-03`) and initially no shipments or receiving stock. These quantities and pack sizes are fictional.

Each shipment contains one product and batch. Each vehicle carries one active shipment. Reserving or replenishing stock affects the selected product/batch only. Received goods enter separate recipient inventory; they do not replenish the warehouse.

The menu provides three preset orders, all addressed to `C-01`:

| Shipment choice | Quantity | Vehicle |
| --- | --- | --- |
| A | 15 crates | V-01 |
| B | 10 crates | V-02 |
| C | 10 crates | V-02 |

After selecting an action, enter A, B, C or an existing shipment ID. Creation prompts for product 1-5; Enter selects milk. B and C share a vehicle, so they cannot both reserve it at once. The existing-ID choice also lets you operate P5 replacement shipments.

Stock, shipments and reservations persist after shutdown. Restarting does not restore the initial catalogue quantities; see [Starting a fresh dataset](#starting-a-fresh-dataset).

## Menu options

| Option | Action | When to use it |
| --- | --- | --- |
| 0 | Exit menu | Leaves containers and workflows running |
| 1 | Create shipment | Choose preset A/B/C, then a product |
| 2 | Show status and instance keys | Inspect progress, holds and keys for Operate |
| 3 | Verify loading | When awaiting loading with no pending command |
| 4 | Dispatch | After loading verification has been processed |
| 5 | Replenish five crates | While the selected shipment waits for stock |
| 6 | Cancel shipment | While waiting for stock |
| 7 | Show activity history | Inspect the shipment's business events |
| 8 | Show warehouse inventory | Check availability by product/batch |
| 9 | Force manual arrival | Test shortcut for simulator-off runs |
| 10 | Record P2-only receipt | Test shortcut; refused while P3 receiving is enabled |
| 11 | Simulate delivery risk | Manual test alert; bypasses Siddhi detection |
| 12 | Accept delay | Answer an active dispatcher alert before arrival |
| 13 | Approve route change | Choose another route for an active alert before arrival |
| 14 | Confirm physical receipt | After automatic arrival and P3 receipt readiness |
| 15 | Submit passing inspection | After physical receipt; quality holds still block admission |
| 16 | Show receiving inventory | Check goods admitted by P3 |
| 17 | Release quality hold | Test stand-in that bypasses P4; does not authorize P5 |
| 18 | Change simulated temperature | After loading verification; choose a scenario below |
| 19 | Run P4 investigation | View the current incident and choose an enabled DCR activity |
| 20 | Manage P5 corrective fulfilment | View, arrange or collect after P4 replacement/return |

HTTP 202 means an action was accepted for processing. Use option 2 to confirm the resulting state before the next action. If an action remains pending for 60 seconds, inspect status and logs before retrying. The terminal prints instance keys for finding the corresponding processes in Operate.

## Demonstration paths

### Normal delivery

Use a fresh dataset and the default 60-minute deadline:

1. Choose **1**, **A**, then a product. Wait for `AWAITING_LOADING` with no pending command.
2. Choose **3**, **A** to verify loading; wait for `AWAITING_DISPATCH`.
3. Choose **4**, **A** to dispatch. The scripted vehicle moves and arrives automatically.
4. Use **2**, **A** until transport is `ARRIVED` and P3 is `AWAITING_RECEIPT`.
5. Choose **14**, **A** for physical receipt. This releases the vehicle.
6. Choose **15**, **A** for a passing inspection. Wait for `ADMITTED`, then choose **16** to see receiving stock.

Arrival alone does not release the vehicle, and receipt alone does not admit stock. A quality hold blocks admission even after a passing inspection.

### Stock shortage, replenishment or cancellation

Create A with milk first: it reserves 15 of the 20 milk crates. Create B with milk next: its ten-crate order waits for stock because only five milk crates remain. Other products cannot satisfy this shortage.

Choose **5**, **B** to add five milk crates, then continue with loading and dispatch; or choose **6**, **B** to cancel and release V-02. After cancelling B, create C with milk to demonstrate the replenishment branch instead. Use **8** to inspect warehouse stock.

### Transport delay and route decision

For more time to answer alerts, set `GPS_TICK_SECONDS=15` in an optional local `.env`, then run `docker compose up -d --wait --wait-timeout 180` to apply it. Start the menu with a short deadline:

```bash
python3 tools/demo.py --deadline-minutes 1
```

Create, load and dispatch a shipment. Siddhi raises a delay alert after three consecutive fresh late ETA observations. Use **2** to view it, then **12** to accept the delay or **13** to approve another route. Route changes apply after simulator acknowledgement. The vehicle keeps moving while the decision is pending; decisions after arrival are refused. Another alert may occur on a new route revision.

Risk creates a quality hold independently of the transport decision. Use **19** for investigation; accepting a delay does not release goods. Option 11 produces a manual alert and should not be used to demonstrate Siddhi detection.

### Temperature incident and P4 investigation

After loading verification, choose **18** and one of these scenarios:

| Scenario | Simulated readings |
| --- | --- |
| `normal` | 3 degrees C |
| `isolated-spike` | One fault reading, then normal |
| `sustained-excursion` | Rising readings followed by 10 degrees C |
| `missing-telemetry` | No readings; a timeout creates an uncertainty hold |

Choose `sustained-excursion`, wait for a quality incident in **2**, then return the scenario to `normal` with **18**. Normal readings alone do not release the hold. Complete dispatch, arrival, receipt (**14**) and inspection (**15**); held goods remain `ON_HOLD`.

Use **19** repeatedly to choose enabled DCR activities. A basic path is `ReviewTemperatureLog`, `AssessEvidence`, then `DecideRelease`, `DecideReplace` or `DecideReturn`, supplying a reason, followed by `CloseInvestigation`. The enabled choices depend on evidence and outstanding requests. Additional checks and cooling requests must be answered before proceeding; cooling acknowledgements, failures and recovery evidence are manual demo inputs.

If newer evidence invalidates an assessment, wait for it to reach P4 and assess again before deciding. Release still requires passed inspection and completed monitoring evaluation before admission. Replacement or return rejects the original goods and starts P5. Use option 19 rather than the option 17 test stand-in for this path.

### P5 corrective fulfilment

After P4 applies replacement or return, choose **20** on the original shipment:

1. Use `arrange` to enter collector, booking reference and scheduled collection time in UTC ISO 8601 format (for example `2026-12-15T14:00:00Z`, adjusted to your run).
2. For replacement, supply a new shipment ID, free vehicle and route. Product, batch, full quantity and recipient come from the original shipment.
3. Operate the replacement by entering its existing shipment ID with **3**, **4**, **14** and **15**. A shortage uses the normal replenishment/cancellation controls.
4. Once the original goods have physical receipt and rejection recorded, use **20**, `collect` on the original and confirm the full booked quantity.
5. Use **20**, `view` to inspect the outcome. Return requires original collection; successful replacement also requires admission of the new goods. Cancelled or rejected replacements produce `FAILED`.

Booking or dispatch alone does not complete fulfilment. Collection changes neither warehouse nor receiving inventory.

## P6 supplier claims

P6 uses the API rather than a menu option. Use a shipment with a current quality incident and an explicit claimable loss. Obtain its `qualityIncidentId` and supporting event references:

```bash
curl -s http://localhost:5001/shipments/SHIPMENT_ID
curl -s http://localhost:5001/shipments/SHIPMENT_ID/events
```

Replace the uppercase placeholders below with those actual values:

```bash
curl -s -X POST http://localhost:5001/claims \
  -H 'Content-Type: application/json' \
  -d '{"incidentId":"INCIDENT_ID","originalShipmentId":"SHIPMENT_ID","lossDescription":"Rejected goods requiring supplier compensation","actor":"demo-operator","evidenceRefs":["EVENT_REFERENCE"]}'
```

Save the returned `claimId`. Check its state every few seconds, for up to 60 seconds, until `SUBMITTED`:

```bash
curl -s http://localhost:5001/claims/CLAIM_ID
```

Simulate the supplier response:

```bash
curl -s -X POST http://localhost:5001/claims/CLAIM_ID/supplier-response \
  -H 'Content-Type: application/json' \
  -d '{"outcome":"SETTLED","actor":"simulated-supplier","reason":"Demo settlement"}'
```

Use `REJECTED` instead of `SETTLED` for the other outcome. Poll the same claim for up to 60 seconds until `CLOSED` with that outcome; if it remains pending, inspect logs. There is one claim per incident. Claims do not change stock or goods quality, and evidence references are operator-provided pointers.

## Optional configuration

Place settings in an untracked `.env` in the project root, or export them in the shell that runs Compose. Apply changes with `docker compose up -d --wait --wait-timeout 180`. Restart the menu to change its command-line options.

| Setting | Default / choice |
| --- | --- |
| `GPS_TICK_SECONDS` | 5; use 15 for a slower route demonstration |
| `P2_SIMULATOR_ENABLED` | `true`; keep enabled for automatic arrival |
| `TOMTOM_API_KEY` | Empty: local demo ETA; set a key for TomTom traffic ETA |
| `DCR_MODE` | `auto`: local DCR unless all repository credentials are configured; `local` forces local execution; `repository` selects hosted execution |
| `DCR_GRAPH_ID`, `DCR_USERNAME`, `DCR_PASSWORD` | Required for hosted DCR; import [the investigation graph](../dcr/p4_quality_investigation.xml) and use its graph ID |

With a TomTom key, provider failure produces unavailable ETA rather than a local fallback. Open-Meteo supplies outdoor weather context; unavailable weather alone does not block the demo. Check `/health` for active integration modes. Keep credentials out of the archive.

The menu also accepts `--base-url http://localhost:5001` and `--deadline-minutes 60`. Retain the default local Siddhi/P3/P4 endpoints for the integrated demonstration.

## Stop and resume

```bash
docker compose stop
docker compose start
```

These preserve the dataset. Closing the menu does not stop containers. Stock and vehicle availability reflect previous actions; choose existing shipment IDs to continue unfinished cases.

## Starting a fresh dataset

SQLite business state and Zeebe/Elasticsearch engine data must stay together. Changing only the registry folder does not create a consistent fresh dataset. To keep earlier data and start a separate dataset, stop the current stack, then use a new project/dataset pair:

```bash
docker compose stop
export COMPOSE_PROJECT_NAME=frostflow-demo
export VERIFY_DATASET=demo-01
export REGISTRY_DIR=./runtime/demo-01
docker compose -f docker-compose.yml -f stage_tests/verification.compose.yml up --build -d --wait --wait-timeout 180
curl -s http://localhost:5001/health
```

Use a new suffix in both `VERIFY_DATASET` and `REGISTRY_DIR` for each fresh run. Before switching, stop the currently selected stack using its own Compose files and variables. Keep only one stack running because they share ports.

For this dataset, stop/resume with:

```bash
docker compose -f docker-compose.yml -f stage_tests/verification.compose.yml stop
docker compose -f docker-compose.yml -f stage_tests/verification.compose.yml start
```

In a new terminal, restore the same three exported values first. Use the same values and both Compose files for recreation or configuration changes too. Do not remove volumes or delete registries to reset a running system.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Startup not ready or port conflict | Check `docker compose ls`, `docker compose ps` and logs; stop another stack using the ports |
| No vehicle available | Finish physical receipt (**14**) for the active delivery, cancel a stock-waiting order (**6**), or choose a fresh dataset |
| Dispatch refused | Wait for loading readiness, run **3**, then wait for dispatch readiness |
| Receipt refused | Wait for automatic arrival and `AWAITING_RECEIPT`; use **14**, not **10** |
| Inspection completed but goods held | Inspect quality/monitoring with **2** and investigate with **19** |
| No P5 case | P4 must apply `DecideReplace` or `DecideReturn`; option 17 does not start P5 |
| Action pending or uncertain | Inspect shipment/claim status and Operate before retrying |

```bash
docker compose logs --tail=100 communication zeebe siddhi
```

For an isolated dataset, add `-f docker-compose.yml -f stage_tests/verification.compose.yml` to diagnostic commands and retain its exported variables. All containers must use the same project and dataset as the application you are inspecting.
