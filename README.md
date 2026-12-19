# ECO-SNAP-2.0 (EcoSnap & Segregate)

**Tagline:** Snap. Sort. Sustain.  
**Repository:** https://github.com/dadapeer79/ECO-SNAP-2.0

EcoSnap is an AI-powered smart waste management and recycling coordination platform designed to make waste segregation, collection, and recycling more efficient.

---

## The Real Idea & Vision

Most recyclable waste ends up in landfills because people aren't sure **which bin** an item belongs in, and even one wrong item can contaminate an entire recycling batch.

EcoSnap goes beyond simple camera-based waste identification—it is a **complete, 3-sided waste collection and recycling coordination ecosystem**:
- **Citizen App:** Waste identification, manual correction, ticket raising, collection requests, tracking, and EcoPoints rewards.
- **Admin Platform:** Ticket management, geospatial heatmaps, waste analytics, and collection coordination.
- **Collector & Scrap Merchant Network:** Collection assignments, scrap recovery, material matching, and incentives for collecting recyclable materials.

**Vision:** Transform waste management from an individual disposal activity into a connected ecosystem where citizens, AI, collection networks, and recycling partners work together toward a cleaner, sustainable environment.

---

## How EcoSnap Works

**Complete Cycle:** `Detect waste → Raise a collection ticket → Verify the waste → Locate & coordinate collection → Connect with scrap merchants/recyclers → Reward users`

1. **AI Waste Detection:** The user scans waste using the mobile camera. On-device TensorFlow Lite (`mobilenet_v1_1.0_224_quant.tflite`) identifies the material and suggests its category (plastic, paper, metal, glass, wet waste, e-waste, or hazardous waste).
2. **Raise a Collection Ticket:** The user confirms or manually corrects the AI-detected category, enters approximate quantity, provides contact details, and selects the pickup location.
3. **Admin Dashboard & Heatmap:** Admins view incoming tickets, waste types, quantities, and pickup locations. A location-based heatmap highlights high-demand areas to optimize collection routes.
4. **Collector & Scrap Merchant Coordination:** Verified collectors or recycling partners receive suitable requests, collect the material, update status, and route recyclables to appropriate scrap merchants or recycling facilities.
5. **Rewards & Engagement:** Users earn **EcoPoints** for verified contributions, unlocking milestones, challenges, and collection achievements.

### Quantity-Based Smart Automation
Sending a collector for very small quantities (e.g., 250 g of metal) is often uneconomical. EcoSnap supports **smart collection thresholds** configurable by waste type and location:
- **Below threshold (e.g., 250 g / 1 kg):** *"You've collected 250 g of recyclable material. Keep contributing! We'll notify you when your collection reaches the pickup threshold."*
- **Threshold reached (1 kg):** *"Great work! Your collection is ready for pickup. You may also be eligible for additional EcoPoints."*

### AI Feedback Loop
When a user corrects an AI prediction (e.g., AI predicts `Plastic`, user corrects to `Metal`), the original prediction and user correction are saved separately, validated through an admin/trusted verification step, and then added to future training datasets for model retraining and evaluation.

---

## Project Status: What's Done & What's Not Done

### What's Done
- **Mobile App Core ([`EcoSnap/mobile-app/`](./EcoSnap/mobile-app/)):** React Native + Expo SDK 51 TypeScript app with navigation, camera scanning, sustainability dashboard, achievements, and offline-first storage (`AsyncStorage` + `expo-file-system`).
- **On-Device AI Pipeline ([`EcoSnap/ai-engine/`](./EcoSnap/ai-engine/)):** TensorFlow Lite integration (`react-native-fast-tflite` + `mobilenet_v1_1.0_224_quant.tflite`), dataset/training scripts, API reference, and deployment docs.
- **Backend Rules & Functions ([`EcoSnap/backend/`](./EcoSnap/backend/)):** Firebase Cloud Functions, [`firestore.rules`](./EcoSnap/backend/firestore-rules/firestore.rules), [`storage.rules`](./EcoSnap/backend/storage-rules/storage.rules), and Firestore indexes.
- **Environment Template & Docs:** [`.env.example`](./EcoSnap/mobile-app/.env.example) and phase/milestone walkthroughs ([`PHASE_1_COMPLETION_CHECKLIST.md`](./EcoSnap/PHASE_1_COMPLETION_CHECKLIST.md)).

### What's Not Done Yet (Roadmap & Priorities)
- **Local Environment Setup:** Move `.env` into `EcoSnap/mobile-app/.env`, install `node_modules`, and run `npm run ts:check` + `npm test`.
- **Full Coordination Cycle:** End-to-end admin dashboard with geospatial heatmaps, collector assignment & status updates, quantity-based automation, and scrap merchant matching.
- **Physical Device & Production EAS Validation:** End-to-end testing on a physical Android/iOS device and final production EAS build validation.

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
- **Data Minimization & Consent:** Collect only necessary contact and pickup location details, obtain user consent, and restrict access to authorized collectors and admins.
- **Environment Variable Isolation:** API keys and Firebase configuration are kept out of source control using `.env` (see [`EcoSnap/mobile-app/.env.example`](./EcoSnap/mobile-app/.env.example)). `.gitignore` blocks `.env` from being committed.
- **Minimal Permissions:** Camera (waste scanning), Location (nearby recycling centers; falls back to manual/offline mode if denied), Notifications (optional eco-reminders).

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

## Submission & Verification Checklist

### Submission Fields
| Field | Status | Notes |
| :--- | :--- | :--- |
| **Project Title** | Ready | ECO-SNAP-2.0 (EcoSnap & Segregate) |
| **Idea Description** | Ready | See [The Real Idea & Vision](#the-real-idea--vision) |
| **GitHub Repository** | Filled | https://github.com/dadapeer79/ECO-SNAP-2.0 |
| **LinkedIn Post** | Filled | Verify link opens the published post directly |
| **X Post** | Optional | — |
| **Kaggle Dataset** | Filled | Verify public access in incognito |
| **Hugging Face Dataset** | Filled | Verify public access in incognito |
| **Additional URL** | Optional | https://adaptionlabs.ai/app (dataset workflow platform) |

### Final Pre-Save Checks
- **Incognito Access:** Open Kaggle and Hugging Face links in an incognito window to confirm judges can access them.
- **LinkedIn Post URL:** Confirm the LinkedIn link opens the actual published post, not just your profile.
- **Hugging Face Model vs. Dataset:** Ensure a trained model repository is published separately if claiming a trained/customized model (the dataset URL alone is a dataset repo).
- **Accurate Claims:** Do not claim model training or offline deployment as completed unless verified end-to-end.

---

## Branch Strategy
- `main` — Production-ready code
- `develop` — Integration branch for features
- `feature/*` — Individual feature branches
