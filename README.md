# ECO-SNAP-2.0 (EcoSnap & Segregate)

**Tagline:** Snap. Sort. Sustain.  
**Repository:** https://github.com/dadapeer79/ECO-SNAP-2.0

EcoSnap is an AI-powered smart waste management and recycling assistant that helps people identify waste materials, segregate them into the right bins, locate nearby recycling centers, and track their environmental impact—even without an internet connection.

---

## The Real Idea

Most recyclable waste ends up in landfills because people aren't sure **which bin** an item belongs in (e.g., contaminated plastics, composite packaging, e-waste vs. general waste). One wrong item can contaminate an entire recycling batch.

**EcoSnap solves this at the moment of disposal:**
- **Instant clarity:** Point your camera at any item and get immediate, on-device classification and disposal instructions.
- **Offline-first by design:** Works in basements, streets, and areas with poor connectivity—no cloud round-trip required for scanning.
- **Habit-forming sustainability:** Turns everyday recycling into measurable impact with eco-points, weekly challenges, and achievements.

---

## How It Works

1. **Snap:** Open the camera in the mobile app and capture or scan a waste item.
2. **Classify (On-Device AI):** The image is processed locally using TensorFlow Lite (`mobilenet_v1_1.0_224_quant.tflite` via `react-native-fast-tflite`) for fast, private inference.
3. **Segregate & Learn:** The app maps the detected item to its waste category (Recyclable, Organic, Hazardous/E-Waste, General) and provides step-by-step preparation & disposal guidance.
4. **Locate & Act:** Use the interactive map to find nearby recycling centers or schedule/request waste pickups.
5. **Track Impact:** Every logged item updates your local sustainability dashboard (eco-points, goals, streaks, and achievements).

---

## Project Status: What's Done & What's Not Done

### What's Done
- **Mobile App Core ([`EcoSnap/mobile-app/`](./EcoSnap/mobile-app/)):** React Native + Expo SDK 51 TypeScript app with navigation, camera scanning, sustainability dashboard, achievements, and offline-first storage (`AsyncStorage` + `expo-file-system`).
- **On-Device AI Pipeline ([`EcoSnap/ai-engine/`](./EcoSnap/ai-engine/)):** TensorFlow Lite integration (`react-native-fast-tflite` + `mobilenet_v1_1.0_224_quant.tflite`), dataset/training scripts, API reference, and deployment docs.
- **Backend Rules & Functions ([`EcoSnap/backend/`](./EcoSnap/backend/)):** Firebase Cloud Functions, [`firestore.rules`](./EcoSnap/backend/firestore-rules/firestore.rules), [`storage.rules`](./EcoSnap/backend/storage-rules/storage.rules), and Firestore indexes.
- **Environment Template & Docs:** [`.env.example`](./EcoSnap/mobile-app/.env.example) and phase/milestone walkthroughs ([`PHASE_1_COMPLETION_CHECKLIST.md`](./EcoSnap/PHASE_1_COMPLETION_CHECKLIST.md)).

### What's Not Done Yet
- **Move `.env` & Install Dependencies:** `.env` is currently at the outer root instead of `EcoSnap/mobile-app/.env`, and `node_modules` is not installed yet in `EcoSnap/mobile-app` or `EcoSnap/backend`.
- **Local Verification:** `npm run ts:check` and `npm test` have not been run yet in this environment.
- **Physical Device & Production EAS Validation:** End-to-end testing on a physical Android/iOS device and final production EAS build validation are still pending.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile App** | React Native (`0.74.5`), Expo (`SDK 51`), TypeScript (`~5.3.3`), React Navigation |
| **On-Device AI** | TensorFlow Lite (`react-native-fast-tflite`), MobileNetV1 (`mobilenet_v1_1.0_224_quant.tflite`), `expo-image-manipulator` |
| **AI Training & Eval** | Python (see [`EcoSnap/ai-engine/`](./EcoSnap/ai-engine/README.md) & [`requirements.txt`](./EcoSnap/ai-engine/requirements.txt)) |
| **Backend & Cloud** | Firebase (`firebase`), Cloud Functions, Cloud Firestore, Firebase Storage |
| **Maps & Device APIs** | `react-native-maps`, `expo-location`, `expo-camera`, `expo-notifications`, `expo-file-system`, `AsyncStorage` |
| **Testing & Tooling** | Jest (`jest-expo`, `ts-jest`), TypeScript (`tsc --noEmit`), EAS Build |

---

## Security & Privacy

- **Offline-First Local Storage:** Detection history, sustainability stats, goals, and achievements are stored locally on the device using `AsyncStorage` and `expo-file-system`. Data does not leave the device automatically; users can manually export/back up JSON via the native share sheet or clear all data from Settings.
- **Firebase Security Rules:** Backend data access is governed by strict rules in [`EcoSnap/backend/firestore-rules/firestore.rules`](./EcoSnap/backend/firestore-rules/firestore.rules) and [`EcoSnap/backend/storage-rules/storage.rules`](./EcoSnap/backend/storage-rules/storage.rules).
- **Environment Variable Isolation:** API keys and Firebase configuration are kept out of source control using `.env` (see [`EcoSnap/mobile-app/.env.example`](./EcoSnap/mobile-app/.env.example)). `.gitignore` blocks `.env` from being committed.
- **Minimal Permissions:**
  - **Camera:** Used only for waste scanning.
  - **Location:** Used to calculate distances to nearby recycling centers (falls back to manual/offline mode if denied).
  - **Notifications:** Optional eco-reminders.

---

## Project Structure & Links

- [`EcoSnap/mobile-app/`](./EcoSnap/mobile-app/) — React Native / Expo mobile application
  - [`.env.example`](./EcoSnap/mobile-app/.env.example) — Required environment variables template
  - [`package.json`](./EcoSnap/mobile-app/package.json) — App dependencies and scripts
- [`EcoSnap/ai-engine/`](./EcoSnap/ai-engine/) — Model training, datasets, evaluation, and TFLite inference scripts
  - [`AI Engine README`](./EcoSnap/ai-engine/README.md)
  - [`API Reference`](./EcoSnap/ai-engine/API_REFERENCE.md)
  - [`Deployment Guide`](./EcoSnap/ai-engine/DEPLOYMENT.md)
- [`EcoSnap/backend/`](./EcoSnap/backend/) — Firebase Cloud Functions, Firestore indexes/rules, and Storage rules
  - [`firestore.rules`](./EcoSnap/backend/firestore-rules/firestore.rules)
  - [`storage.rules`](./EcoSnap/backend/storage-rules/storage.rules)
- [`EcoSnap/android-native/`](./EcoSnap/android-native/) — Native Android project files
- [`EcoSnap/docs/`](./EcoSnap/docs/) — Additional project documentation

---

## Setup & Running Locally

### 1. Configure Environment Variables
Move or copy your `.env` file into `EcoSnap/mobile-app/.env`:
```powershell
Move-Item .\.env .\EcoSnap\mobile-app\.env
```

### 2. Install Dependencies & Start
```powershell
cd EcoSnap\mobile-app
npm install
npm start
```

### 3. Validation & Tests
```powershell
# TypeScript type-check
npm run ts:check

# Run Jest test suite
npm test
```

---

## Branch Strategy
- `main` — Production-ready code
- `develop` — Integration branch for features
- `feature/*` — Individual feature branches
