# Iteration 01 – Baseline Prototype (Marian Institute)

## Purpose
This folder preserves the supplied baseline project files and technical screenshots for the Marian Institute Smart Classroom Environment Monitoring and Energy-Awareness System. It is the comparison point for later development iterations.

## Supplied baseline source files
- `source/node-red/Marian_Smart_Classroom_Node_RED_Flow.json` – supplied Node-RED flow export.
- `source/dashboard/Marian_Smart_Classroom_Dashboard_2026.html` – supplied standalone HTML dashboard.
- `source/firmware/` – reserved for the actual ESP32 Arduino `.ino` firmware. **No `.ino` file was included in the uploads for this package; add the genuine firmware file when available. No substitute code has been fabricated.**

## Technical configuration visible in supplied files
- MQTT topic: `marian-institute/katunayake/classroom01/telemetry/mi45`
- MQTT broker in the Node-RED flow: `broker.hivemq.com`, port `1883`
- Browser dashboard WebSocket broker: `wss://broker.hivemq.com:8884/mqtt`
- Dashboard subscribes directly to MQTT over WebSocket. Node-RED separately receives and processes MQTT messages.
- Dashboard displays temperature (°C), humidity (%), light sensor raw ADC, PIR motion status, alerts, energy-awareness recommendations, last-update time and latest payload.
- Node-RED flow parses JSON and derives temperature, humidity, light and motion status, alerts and recommendations.
- The Node-RED flow includes example thresholds: temperature >= 30, humidity >= 70 and light raw ADC < 1000. The supplied HTML dashboard uses its own light threshold of < 1200. These are different values in the supplied files and should be checked/justified before claiming consistent behaviour.

## Screenshot evidence
`evidence/screenshots/` contains the 44 original JPEG screenshots supplied in `iot screenshots.zip`. They are retained with their original filenames. They should be individually reviewed and captions added only where the screenshot content has been confirmed. These are technical development screenshots; they do not automatically prove end-user testing.

## Test records
`evidence/test-records/` contains a baseline test record template. Fill in actual test dates, observed results and evidence references after repeating the tests. Do not claim a test passed unless it was performed and observed.

## Baseline limitations to preserve accurately
- The project is a Wokwi simulation; the supplied evidence does not establish physical deployment or calibrated physical sensor accuracy.
- LDR output is raw ADC, not lux.
- PIR indicates movement; it does not count people or confirm an empty classroom.
- Recommendations are advisory; the prototype does not automatically switch lights or fans.
- No measured electricity consumption or energy savings are established.
- The MQTT configuration uses a public broker without TLS in the Node-RED connection shown; do not describe it as production-secure.
- The uploaded HTML already contains explanatory notes about raw ADC, PIR limitations and advisory recommendations. Preserve this exact supplied file as the baseline; do not claim those notes were introduced in a later iteration unless you have an earlier authentic version showing otherwise.

## Missing evidence to add
1. The genuine ESP32 `.ino` source file used for this baseline.
2. Actual test execution records (date, test inputs/actions, expected result, observed result, pass/fail, screenshot filename).
3. If available, original Wokwi project export/link and any version evidence showing when this baseline was captured.

## Version-control integrity
This folder is a snapshot of the files supplied for Iteration 01. Upload it as a new GitHub commit with a truthful commit message. Do not backdate commits or state that the source files were captured earlier than they were.
