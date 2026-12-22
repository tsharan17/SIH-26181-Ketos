<div align="center">

<img src="docs/images/banner.svg" alt="PRAANA" width="100%">

# PRAANA

## ***"Not just a wearable. A physiological co-pilot."***

**A real-time health dashboard that reads your body and your surroundings together.**<br>
Heart rate, oxygen, temperature and movement, set against personal baselines and live weather, in English and Telugu.

[![Live](https://img.shields.io/badge/live-open%20the%20app-2ea44f?style=for-the-badge)](https://praana-sih.web.app)

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![Next.js: 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React: 19](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=white)
![TypeScript: 5](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
![Firebase: 12](https://img.shields.io/badge/Firebase-12-ffca28?logo=firebase&logoColor=white)
![Tailwind CSS: 4](https://img.shields.io/badge/Tailwind%20CSS-4-06b6d4?logo=tailwindcss&logoColor=white)

**[Try it](#try-it)** · **[How it works](#how-it-works)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>💓 Watch</h3><sub>Vitals, movement and air around you</sub></td>
    <td align="center" width="25%"><h3>🧭 Understand</h3><sub>A Health Reserve score and four risk levels</sub></td>
    <td align="center" width="25%"><h3>⏱️ Look ahead</h3><sub>How long until it becomes a problem</sub></td>
    <td align="center" width="25%"><h3>🆘 Act</h3><sub>Clear advice, and an emergency capsule after a fall</sub></td>
  </tr>
</table>

> **The idea:** a heart rate of 140 means something different when you are running, sitting still or standing in a heat wave.
> PRAANA looks at the context before it speaks.

*Smart India Hackathon · Team Ketos*

</div>

---

## Contents

[The problem](#the-problem) · [Try it](#try-it) · [How it works](#how-it-works) · [Features](#features) · [Hardware](#hardware) · [Run it yourself](#run-it-yourself) · [Data in Firestore](#data-in-firestore) · [Repository map](#repository-map) · [What is and is not built](#what-is-and-is-not-built) · [Team](#team) · [Contributing](#contributing) · [Tech stack](#tech-stack) · [Licence](#licence)

> [!CAUTION]
> A hackathon prototype for demonstration. **Not a medical device.** Do not use it to make health decisions or to call for help.

## The problem

> [!IMPORTANT]
> Fitness trackers show numbers. During heat waves, floods and pollution, people need to know **what those numbers mean here and now**,
> in their own language, even when the network is down.

## Try it

Open **[praana-sih.web.app](https://praana-sih.web.app)** and sign in with Google. No hardware is needed.

1. Complete the 5-step calibration: about you, health, lifestyle, environment and emergency contact.
2. The dashboard opens in **Simulation Mode**.
3. Choose scenarios from the bar at the bottom. Start with *Heat exposure*, then *Fall*.
4. Switch the language to **తెలుగు**.

## How it works

```mermaid
flowchart LR
    SIM([21 simulated<br/>scenarios]) --> ST[App state<br/>Zustand]
    ESP([ESP32<br/>over Wi-Fi]) --> ST
    ST --> EN[Inference engine<br/>in the browser]
    EN --> R([Health Reserve ·<br/>risk · advice · forecast])
    WX([Open-Meteo<br/>weather and air]) --> W([Wearable page])
    MAP([Windy map]) --> D([Disaster page])
    ESP --> FB[(Firestore)]
```

The engine is **rule-based, not a trained model**. It runs in the browser on every animation frame, in Simulation Mode:

| Step | What it does |
|---|---|
| **1 · Sensors** | Moves readings smoothly toward the scenario's targets |
| **2 · Risk by type** | Scores heat, breathing and heart risk from 0 to 100 |
| **3 · Context** | A fall comes first, then the situation: heat, dehydration, breathing strain, heart event and more |
| **4 · Output** | Health Reserve (0 to 10,000), risk level, advice and time horizon |
| **5 · Side effects** | Hydration, fatigue, exposure, power-saving and hazard flags |

**Risk levels:** ✅ SAFE · ⚠️ CAUTION · 🔴 HIGH RISK · 🆘 EMERGENCY

<details>
<summary><b>The model the team is designing toward</b></summary>

The target design scores each reading against a personal baseline. It is described in [AI_MODEL_SPECIFICATIONS.md](AI_MODEL_SPECIFICATIONS.md), and the current engine simplifies it:

- **Baseline:** maximum heart rate from `220 − age`, with thresholds adjusted for conditions such as asthma.
- **Local against regional temperature:** a gap above 15 °C suggests a dangerous spot, such as a hot car.
- **Falls:** acceleration `√(x² + y² + z²)`, looking for free fall, impact, then stillness.
- **Reserve:** `100 − (oxygen + heart rate + environment penalties) × baseline factor`.

</details>

## Features

| Feature | What it does |
|---|---|
| 📊 **Dashboard** | Reserve, vitals, ECG trace, risks, advice and emergency capsule |
| ⌚ **Wearable** | Sensor stream beside live weather and air quality |
| 🌱 **Recovery** | Suggestions based on your current state |
| 🗺️ **Disaster** | Windy map that changes layer with the hazard |
| 🧪 **AI Lab** | A walk through the pipeline (demonstration values) |
| 📅 **Calendar** | Health calendar, in development |
| 👩 **Cycle tracking** | Current phase on the dashboard |
| 🎮 **Wellness points** | Rewards for healthy habits |
| 🌐 **Two languages** | English and Telugu |

<details>
<summary><b>The 21 scenarios</b></summary>

The last column is what the current engine shows.

| Mode | Scenario | Risk shown |
|---|---|---|
| 1 | Normal | SAFE |
| 2 | Exercise | SAFE |
| 3 | High heart rate while still, irregular ECG | EMERGENCY |
| 4 | Heat exposure, up to 41 °C | CAUTION, then HIGH RISK above 38 °C |
| 5 | Heat with exertion | CAUTION |
| 6 | Dehydration | CAUTION |
| 7 | Poor air | CAUTION, with hazard alert |
| 8 | Low oxygen, down to 88% | CAUTION, then HIGH RISK below 92% |
| 9 | Fatigue | SAFE, with high fatigue |
| 10 | Fall | EMERGENCY |
| 11 | Fall with normal vitals | EMERGENCY |
| 12 | Local heat trap | CAUTION |
| 13 | Extreme weather | CAUTION, with hazard alert |
| 14 | Heat wave | CAUTION, with hazard alert |
| 15 | Flood | SAFE, with hazard alert and mesh view |
| 16 | Cyclone | SAFE, with hazard alert and mesh view |
| 17 | Offline | SAFE, with mesh view |
| 18 | Old weather data | SAFE, limited connection |
| 19 | Sensor failure | SAFE, sensor marked disconnected |
| 20 | Several problems at once | EMERGENCY |
| 21 | Recovery | SAFE |

</details>

## Hardware

| Sensor | Measures |
|---|---|
| MAX30102 | Heart rate and blood oxygen |
| MLX90614 or DHT11 | Temperature |
| BME688 | Gas, humidity and pressure |
| MPU6050 or MPU6500 | Movement and falls |
| AD8232 | ECG (simulated in the app) |

The controller is an ESP32-S3. **Its firmware is not in this repository.** Your board needs to serve this at `http://<ip>/health`, with CORS enabled:

```json
{
  "heartRate": 78.4,
  "spo2": 97.6,
  "temperature": 27.1,
  "humidity": 54.2,
  "motion": 1.05,
  "fallDetected": false
}
```

Switch to **Hardware Mode**, enter the address and press **Wi-Fi Connect**. The app reads it five times a second. Because it is plain HTTP, run the app locally: a browser on the HTTPS site will block it.

## Run it yourself

You need Node.js 20.9+ and your own Firebase project.

```bash
git clone https://github.com/tsharan17/SIH-26181-Ketos.git
cd SIH-26181-Ketos
npm install
```

> [!WARNING]
> `src/lib/firebase.ts` is deliberately kept out of the repository. **The app will not build until you create it:**

```ts
import { initializeApp, getApps, getApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";

const app = getApps().length ? getApp() : initializeApp({
  apiKey: "...", authDomain: "...", projectId: "...",
  storageBucket: "...", messagingSenderId: "...", appId: "...",
});

export const auth = getAuth(app);
export const db = getFirestore(app);
```

Turn on Google sign-in and Firestore in the Firebase console, then:

```bash
npm run dev
```

Open http://localhost:3000.

<details>
<summary><b>Optional Python backend</b></summary>

```bash
cd backend
pip install -r requirements.txt torch
python main.py
```

It runs at http://localhost:8000. It is a **placeholder**: calibration and adaptation return prepared replies, and the prediction endpoint runs an untrained transformer on random input.
`torch` is needed but missing from `requirements.txt`. On Windows, `start_my_health.bat` starts both parts (install the npm packages, and `torch`, first).

</details>

## Data in Firestore

| Path | What is stored |
|---|---|
| `/users/{uid}` | Profile from calibration |
| `/live_vitals/current` | Latest readings, at most every 2 seconds |
| `/emergency_alerts/{id}` | One record for each fall reading |

## Repository map

| Path | What is in it |
|---|---|
| `src/app/` | Pages |
| `src/simulation/engine.ts` | The inference engine and scenarios |
| `src/components/` | Layout, calibration, ESP32 connection and scenario panel |
| `src/store/usemyhealthStore.ts` | App state |
| `src/lib/firebaseSync.ts` | Firestore sync |
| `src/locales/translations.ts` | English and Telugu text |
| `backend/` | Placeholder Python service |
| `AI_MODEL_SPECIFICATIONS.md` | Target AI design |

## What is and is not built

| Piece | Status |
|---|---|
| Dashboard, scenarios, calibration, two languages | Built, and live |
| ESP32 over Wi-Fi | Client built. In Hardware Mode the engine does not yet recalculate risk or advice |
| Bluetooth | Connects to a device but does not read data yet |
| LoRa mesh and emergency broadcast | **Shown in the interface only.** Nothing is transmitted |
| Alerts to a health professional | Placeholder that prints to the console |
| Live vitals | One shared document for all users; needs a per-user path before real use |
| Trained AI model | Planned |
| Medical validation | None |

## Team

**Team Ketos**, Smart India Hackathon, problem statement 26181.

> *“Healthcare should not be reactive. It should be predictive, contextual, and always with you.”*

## Contributing

Fork the repository, create a branch, commit, push and open a pull request.

## Tech stack

Next.js · React · TypeScript · Tailwind CSS · Zustand · Recharts · Firebase · Open-Meteo · Windy · FastAPI · ESP32-S3

## Licence

[MIT](LICENSE).
