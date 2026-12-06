# Bharat Remap Pro — ECU Calibration Studio

Bharat Remap Pro is an experimental vehicle calibration workspace focused on Indian vehicle profiles. The application brings OBD-II workflow simulation, editable calibration maps, diagnostic trouble-code examples, AI-assisted tuning guidance, and cloud-backed user features into one interface.

**Important safety notice:** This is not a certified ECU flashing tool or a substitute for professional calibration. Incorrect ECU changes can damage an engine, compromise emissions compliance, affect road safety, or void warranties. Treat simulated readings and generated tuning suggestions as demonstrations only. Do not flash a vehicle ECU using unvalidated values.

## Capabilities

- **OBD-II workspace:** UI for vehicle selection, connection-state simulation, protocol display, and diagnostic workflows.
- **Calibration map editor:** Ignition, fuel, and boost map views with manual editing and undo/redo history.
- **Vehicle and DTC examples:** Curated Indian vehicle profiles and demonstration diagnostic trouble codes.
- **AI-assisted tuning:** Gemini integration for structured tuning guidance.
- **Cloud and account features:** Firebase authentication and saved-tune workflows.
- **Productivity integrations:** Google Tasks and Google Keep integration points.

Some displayed telemetry and vehicle behavior are simulated. Confirm each feature's implementation and supported hardware before relying on it with a real vehicle.

## Try the hosted AI Studio build

[Open the Bharat Remap Pro app in Google AI Studio](https://ai.studio/apps/193e1a25-487f-4da4-9fe2-646f56b783e0)

## Run locally

**Prerequisites:** Node.js and npm.

```bash
git clone https://github.com/nachikethjo-jpg/AUTOTUNE-.git
cd AUTOTUNE-
npm install
```

Create a local .env.local file and configure GEMINI_API_KEY for Gemini-backed features. Configure Firebase and any Google API credentials required by the integrations. Do not commit secrets.

```bash
npm run dev
```

Other available scripts:

```bash
npm run lint
npm run build
npm start
```

## Safety and validation

- Use simulated/demo mode for exploration unless the hardware and workflow have been independently validated.
- Never apply generated calibration values directly to a road vehicle.
- Validate changes on appropriate controlled test equipment with qualified calibration expertise.
- Check local emissions, roadworthiness, warranty, and vehicle-safety requirements.
- Keep API keys and Firebase credentials out of source control.

## Contributing

Issues and pull requests are welcome. Include the vehicle/profile involved, reproducible steps, expected and actual behavior, and relevant logs or screenshots. Do not publish personal vehicle identifiers, credentials, or private telemetry.

## Project status

This is an experimental software project. Contributions that improve simulation labeling, diagnostics accuracy, input validation, documentation, and test coverage are welcome.

## License

No license is currently specified. Unless a license is added, standard copyright applies and reuse permissions are not granted by default.
