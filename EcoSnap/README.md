# EcoSnap & Segregate

**Snap. Sort. Sustain.**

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

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile App** | React Native (`0.74.5`), Expo (`SDK 51`), TypeScript (`~5.3.3`), React Navigation |
| **On-Device AI** | TensorFlow Lite (`react-native-fast-tflite`), MobileNetV1 (`mobilenet_v1_1.0_224_quant.tflite`), `expo-image-manipulator` |
| **AI Training & Eval** | Python (see [`ai-engine/`](./ai-engine/README.md) & [`requirements.txt`](./ai-engine/requirements.txt)) |
| **Backend & Cloud** | Firebase (`firebase`), Cloud Functions, Cloud Firestore, Firebase Storage |
| **Maps & Device APIs** | `react-native-maps`, `expo-location`, `expo-camera`, `expo-notifications`, `expo-file-system`, `AsyncStorage` |
| **Testing & Tooling** | Jest (`jest-expo`, `ts-jest`), TypeScript (`tsc --noEmit`), EAS Build |

---

## Security & Privacy

- **Offline-First Local Storage:** Detection history, sustainability stats, goals, and achievements are stored locally on the device using `AsyncStorage` and `expo-file-system`. Data does not leave the device automatically; users can manually export/back up JSON via the native share sheet or clear all data from Settings.
- **Firebase Security Rules:** Backend data access is governed by strict rules in [`backend/firestore-rules/firestore.rules`](./backend/firestore-rules/firestore.rules) and [`backend/storage-rules/storage.rules`](./backend/storage-rules/storage.rules).
- **Environment Variable Isolation:** API keys and Firebase configuration are kept out of source control using `.env` (see [`mobile-app/.env.example`](./mobile-app/.env.example)). Never commit `.env` files to Git.
- **Minimal Permissions:**
  - **Camera:** Used only for waste scanning.
  - **Location:** Used to calculate distances to nearby recycling centers (falls back to manual/offline mode if denied).
  - **Notifications:** Optional eco-reminders.

---

## Project Structure & Links

- [`mobile-app/`](./mobile-app/) — React Native / Expo mobile application
  - [`.env.example`](./mobile-app/.env.example) — Required environment variables template
  - [`package.json`](./mobile-app/package.json) — App dependencies and scripts
- [`ai-engine/`](./ai-engine/) — Model training, datasets, evaluation, and TFLite inference scripts
  - [`AI Engine README`](./ai-engine/README.md)
  - [`API Reference`](./ai-engine/API_REFERENCE.md)
  - [`Deployment Guide`](./ai-engine/DEPLOYMENT.md)
- [`backend/`](./backend/) — Firebase Cloud Functions, Firestore indexes/rules, and Storage rules
  - [`firestore.rules`](./backend/firestore-rules/firestore.rules)
  - [`storage.rules`](./backend/storage-rules/storage.rules)
- [`android-native/`](./android-native/) — Native Android project files
- [`docs/`](./docs/) — Additional project documentation

---

## Setup & Running Locally

### 1. Configure Environment Variables
Copy the example env file into `mobile-app/.env` and fill in your Firebase and Google Maps keys:
```powershell
cd mobile-app
Copy-Item .env.example .env
```

### 2. Install Dependencies & Start
```powershell
cd mobile-app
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
