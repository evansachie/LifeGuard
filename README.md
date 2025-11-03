# LifeGuard: Wearable Health & Environmental Monitoring System

<div align="center">

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<br />

<p align="center">
  <img src="docs/images/landing-page.png" alt="LifeGuard landing page"/>
</p>

<p align="center">
  <strong>A low-cost wrist-worn prototype for fall detection and environmental monitoring, with web and mobile companion apps.</strong>
</p>

<p align="center">
  <a href="https://lifeguard-vert.vercel.app">Live web app</a>
  ·
  <a href="https://studio.edgeimpulse.com/public/657930/live">Edge Impulse project</a>
  ·
  <a href="https://documenter.getpostman.com/view/28591712/2sB2qak2v6">API docs</a>
  ·
  <a href="https://github.com/evansachie/LifeGuard/issues">Report a bug</a>
</p>

</div>

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Status and Limitations](#status-and-limitations)
- [Hardware](#hardware)
- [Machine Learning (Fall Detection)](#machine-learning-fall-detection)
- [System Architecture](#system-architecture)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
- [Screenshots](#screenshots)
- [Live Deployment](#live-deployment)
- [Team](#team)
- [Contributing](#contributing)
- [License](#license)

## Overview

LifeGuard is a final-year Computer Engineering project (University of Ghana, 2024/2025). It combines an **Arduino Nicla Sense ME** wearable with a web dashboard, a Flutter mobile app and cloud services. The goal is to see how far a single low-cost board can go toward combining personal safety (fall alerts) with environmental awareness (air quality, temperature, humidity, pressure).

### Motivation

- **Fragmented tools**: fall detection, air-quality monitoring and wellness tracking usually need separate devices or apps.
- **Cost**: premium smartwatches cost several hundred US dollars, which puts them out of reach for many people who would benefit most.
- **Siloed data**: health and environmental readings are rarely viewed together.

LifeGuard is a working prototype. It is not a certified medical device.

## Features

### Wearable (Nicla Sense ME firmware)

- Streams temperature, humidity, barometric pressure, accelerometer, gyroscope and orientation (quaternion) data over Bluetooth Low Energy (BLE)
- Air-quality estimates (IAQ index, estimated CO₂, gas resistance) from the BME688 sensor through Bosch's BSEC library
- On-device fall/activity classification with an Edge Impulse model ([details](#machine-learning-fall-detection))
- Step counting and activity recognition using the BHI260AP sensor hub's built-in features
- RGB LED status (turns red when a fall is flagged)

### Web dashboard (React + TypeScript)

- Connects to the device directly from the browser with Web Bluetooth and shows live sensor data
- Live readings synced to Firebase Realtime Database
- Analytics, downloadable health report, pollution map (Mapbox), health tips (MyHealthfinder API)
- Emergency contacts with email verification, test alerts and alert history
- Medication tracker, exercise routines, memos, wellness hub (breathing, meditation, ambient sounds from Freesound)
- Document Q&A: upload a health PDF and ask questions about it (RAG service)

### Mobile app (Flutter)

- Pairs with the device over BLE and shows live readings
- When the on-device model reports a fall, sends an email alert, including location if available, to the user's verified emergency contacts
- Emergency contacts, medications, health tips, voice commands, wellness features

### Backend

- **.NET 8 API**: accounts, JWT authentication, Google OAuth, OTP email verification, profile photos (Cloudinary), health report
- **Node.js/Express API**: memos, emergency contacts and alerts, health metrics, medications, exercise, preferences, voice-command parsing
- **Python RAG service (FastAPI)**: PDF ingestion and question answering with LangChain/LangGraph, Pinecone and a Groq-hosted Llama 3.1 model

## Status and Limitations

This repository is a student prototype. Please read the following before reusing the code or results:

- **Two firmware variants.** `firmware/lifeguard-ml-firmware` runs the Edge Impulse model, and the mobile app pairs with it. `firmware/web-dashboard` uses a rule-based fall check plus the BHI260AP's built-in activity recognition, and the web dashboard pairs with that. Neither fall-detection path has been evaluated on real-world falls.
- **The ML results are offline results on a small imported dataset.** See [Results and caveats](#results-and-caveats).
- **No heart-rate or SpO₂ sensing.** A MAX30102 module was considered as an add-on but is not supported by the current firmware. The vitals section of the web health report (heart rate, blood pressure) currently shows *generated sample values*, not measurements.
- **SMS alerts are not implemented.** `node-server/services/smsService.js` is a stub that only logs. Alerts are delivered by email.
- **Not certified.** The enclosure has no IP rating. The system has not been audited for medical-device or health-data regulatory compliance (e.g. HIPAA).
- **No automated test suite or CI pipeline.**

## Hardware

### Core board: Arduino Nicla Sense ME

| Component | Details |
|-----------|---------|
| MCU | Nordic nRF52832 (inside the u-blox ANNA-B112 module): Arm Cortex-M4F @ 64 MHz, 512 KB flash, 64 KB RAM |
| Motion | Bosch BHI260AP: 6-axis IMU (accelerometer + gyroscope) with programmable sensor hub |
| Magnetometer | Bosch BMM150 |
| Pressure | Bosch BMP390 |
| Environmental | Bosch BME688: gas (VOCs), temperature, humidity, pressure |
| Connectivity | Bluetooth Low Energy |
| Power | BQ25120A power-management IC with LiPo charging |

### Prototype parts

| Item | Purpose | Cost (GH₵) |
|------|---------|-----------:|
| Arduino Nicla Sense ME | Main board and sensors | 1,500.00 |
| LiPo battery, 3.7 V 400 mAh | Power | 95.00 |
| 3D-printed enclosure + strap | Housing | ~50.00 |
| **Core build total** | | **~1,645.00** |

Optional add-ons evaluated but **not supported by the current firmware**: MAX30102 heart-rate/SpO₂ module (GH₵ 64) and a small LCD (GH₵ 90).

### Board reference

<div align="center">
  <img src="docs/images/nicla-block-diagram.png" alt="Nicla Sense ME block diagram" width="700"/>
  <p><em>Nicla Sense ME block diagram (source: Arduino)</em></p>
</div>

<div align="center">
  <img src="docs/images/nicla-pinout.png" alt="Nicla Sense ME pinout" width="700"/>
  <p><em>Nicla Sense ME pinout (source: Arduino)</em></p>
</div>

### Assembly and enclosure

<div align="center">
  <img src="docs/images/hardware-assembly.png" alt="Hardware assembly" width="600"/>
  <p><em>Prototype assembly</em></p>
</div>

<div align="center">
  <img src="docs/images/solidworks-design.png" alt="SolidWorks enclosure design" width="700"/>
  <p><em>Enclosure designed in SolidWorks</em></p>
</div>

<div align="center">
  <img src="docs/images/final-design.png" alt="Final prototype" width="700"/>
  <p><em>3D-printed prototype with watch strap</em></p>
</div>

### BLE interface

All characteristics live under service `19b10000-0000-537e-4f6c-d104768a1214`. The middle block of each characteristic UUID is listed below (`19b10000-XXXX-537e-4f6c-d104768a1214`).

| ID | Data | Firmware |
|----|------|----------|
| 2001 / 3001 / 4001 | Temperature / humidity / pressure | both |
| 5001 / 6001 / 7001 | Accelerometer / gyroscope / quaternion | both |
| 8001 | RGB LED (write) | both |
| 9001 / 9002 / 9003 | BSEC IAQ / estimated CO₂ / gas resistance | both |
| 8005 | Edge Impulse inference label | `lifeguard-ml-firmware` |
| 8006 / 8007 | Fall flag / activity inference | `web-dashboard` |
| A001 / A002 / A003 | Activity / step count / step detector | `web-dashboard` |

## Machine Learning (Fall Detection)

The model was built in Edge Impulse: **[public project 657930](https://studio.edgeimpulse.com/public/657930/live)**.

<div align="center">
  <img src="docs/images/impluse-design.png" alt="Edge Impulse project dashboard" width="800"/>
</div>

### Dataset

<div align="center">
  <img src="docs/images/dataset-overview.png" alt="Edge Impulse dataset overview" width="700"/>
</div>

- **Source**: imported from an existing public fall-detection dataset. The team did not record it.
- **Size**: 284 one-second samples (18 min 5 s in total)
- **Input**: 3-axis accelerometer (accX, accY, accZ) at 10 Hz
- **Labels**: `falling`, `still`, `walking`, `unknown`
- **Split**: 202 training / 82 test samples (~67% / 33%)

### Pipeline

1. 1-second windows of accelerometer data
2. Edge Impulse **Spectral Analysis** block (frequency and statistical features)
3. A **small fully connected neural network (MLP)** classifier
4. Export as an int8-quantized Arduino library

### Results and caveats

| Metric | Value | Notes |
|--------|-------|-------|
| Validation accuracy | 100.0% | float32 (unoptimized) model |
| Test accuracy | 99.5% | float32 model, 4-class accuracy over the 82 test samples; not a fall-specific metric |
| Inference latency | 2 ms | Edge Impulse **estimate** for the int8 model on an Arduino Nicla Vision (Cortex-M7 @ 480 MHz) |
| Peak RAM / flash | 1.8 KB / 17.0 KB | Same estimate, int8 model |

Read these numbers with the following in mind:

- **The test set is small** (82 one-second samples), and the accuracy reported by Edge Impulse is for the float32 model, not the quantized int8 model that runs on the device.
- **The samples are slices of longer recordings** (suffixes `.s1`–`.s5`). If slices of one recording fall into both the training and test sets, the test score overstates performance on unseen people and recordings. A split by recording or by subject would be more reliable.
- **The latency and memory figures are estimates for a different board.** They were computed for the Nicla Vision. The deployed target, the Nicla Sense ME, has a slower Cortex-M4 @ 64 MHz, so on-device latency will be higher. It has not been measured.
- **No real-world validation.** The model has not been tested against real falls or against false-alarm rates during daily activities.

### On-device deployment

`firmware/lifeguard-ml-firmware/src/main.cpp` samples the accelerometer at about 10 Hz and fills a 1-second window. It then runs the classifier on the Nicla Sense ME. If a label scores above 0.7 confidence, the firmware publishes it on BLE characteristic `8005`. The mobile app treats a `falling` result as a fall event and sends an alert.

## System Architecture

<div align="center">
  <img src="docs/images/system-architecture.PNG" alt="System architecture" width="800"/>
</div>

1. **Device**: the Nicla Sense ME reads sensors, runs fall detection and exposes the data as a BLE GATT service.
2. **Clients**: the web app (Web Bluetooth) and the mobile app (`flutter_blue_plus`) connect to the device, display data and handle alerts. The web app also writes live readings to Firebase Realtime Database.
3. **Services**:
   - **.NET 8 API**: identity, authentication, profiles, photos, health report (PostgreSQL)
   - **Node.js API**: app features and emergency alerts (PostgreSQL)
   - **RAG service**: PDF question answering (FastAPI, Pinecone)
4. **External APIs**: Mapbox (maps), MyHealthfinder (health tips), Freesound (sounds), Cloudinary (photos), Mailgun (account emails), Gmail SMTP via Nodemailer (alert emails), Google OAuth

<div align="center">
  <img src="docs/images/working-system-overview.PNG" alt="Data flow overview" width="800"/>
</div>

<div align="center">
  <img src="docs/images/pictorial-system-overview.png" alt="Pictorial system overview" width="800"/>
  <p><em>Conceptual overview of the intended users and stakeholders</em></p>
</div>

### Hosting

- **Web**: Vercel
- **APIs**: Render
- **Database**: PostgreSQL on Neon
- **Live sensor data**: Firebase Realtime Database

## Getting Started

### Prerequisites

- Node.js 18+
- .NET SDK 8.0 and the EF Core CLI (`dotnet tool install --global dotnet-ef`)
- Flutter SDK (Dart 3.6+)
- Python 3.10+
- PostgreSQL 15+
- PlatformIO (for the ML firmware) and/or Arduino IDE (for the sketches)
- Hardware: Arduino Nicla Sense ME, 3.7 V LiPo battery, USB cable

### 1. Clone

```bash
git clone https://github.com/evansachie/LifeGuard.git
cd LifeGuard
```

### 2. Configure environment

```bash
cp web/.env.example web/.env
cp node-server/.env.example node-server/.env
cp mobile/.env.example mobile/.env
cp backend/.env.example backend/.env.local
cp rag/app/.env.example rag/app/.env
```

Fill in the values in each file. The .NET API and RAG examples note what each key is for.

### 3. .NET API

Run these from `backend/LifeGuard`. The API loads `../.env.local` relative to the working directory.

```bash
cd backend/LifeGuard
dotnet ef database update --project ../Persistence --context LifeGuardDbContext
dotnet ef database update --project ../Identity --context LifeGuardIdentityDbContext
dotnet run
```

Runs on `http://localhost:5152` by default (see `backend/LifeGuard/Properties/launchSettings.json`).

### 4. Node.js API

```bash
cd node-server
npm install
npm start
```

Runs on `http://localhost:5001` unless `PORT` is set.

### 5. RAG service

```bash
cd rag
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### 6. Web dashboard

```bash
cd web
npm install
npm run dev
```

Vite serves the app on `http://localhost:5173`. Web Bluetooth requires a Chromium-based browser.

### 7. Mobile app

```bash
cd mobile
flutter pub get
flutter run
```

### 8. Firmware

**ML firmware (PlatformIO).** The Edge Impulse library is not committed. Export it from the [Edge Impulse project](https://studio.edgeimpulse.com/public/657930/live) (*Deployment → Arduino library*), then unzip it into `firmware/lifeguard-ml-firmware/lib/`, so that `LifeGuard_inferencing.h` resolves. Update `monitor_port` in `platformio.ini` for your machine, then:

```bash
cd firmware/lifeguard-ml-firmware
pio run --target upload
```

**Web-dashboard firmware (Arduino IDE).** Open `firmware/web-dashboard/web-dashboard.ino`, install the `Arduino_BHY2` and `ArduinoBLE` libraries, select the Nicla Sense ME board and upload.

## Project Structure

```
LifeGuard/
├── backend/                  # .NET 8 API (clean architecture)
│   ├── LifeGuard/            # API host: controllers, Program.cs
│   ├── Application/          # Contracts and use cases
│   ├── Domain/               # Entities
│   ├── Identity/             # ASP.NET Identity, auth, migrations
│   ├── Infrastructure/       # Email, OTP, encryption, external services
│   └── Persistence/          # EF Core DbContext and migrations
├── node-server/              # Node.js/Express API
│   ├── routes/               # Route handlers
│   ├── services/             # Email, SMS stub, NLP, notifications
│   ├── middleware/
│   ├── database/
│   └── templates/            # Email templates
├── rag/                      # FastAPI document Q&A service
├── web/                      # React + TypeScript + Vite dashboard
│   └── src/                  # components, pages, contexts, services, hooks
├── mobile/                   # Flutter app
│   └── lib/                  # screens, providers, services, models, widgets
├── firmware/
│   ├── lifeguard-ml-firmware/  # PlatformIO project with Edge Impulse inference
│   ├── web-dashboard/          # Arduino sketch used by the web dashboard
│   └── test-sketches/          # Sensor and activity-recognition tests
└── docs/
    ├── images/
    ├── lifeGuard.json          # OpenAPI spec (.NET + Node APIs)
    └── lifeguard_rag.json      # OpenAPI spec (RAG service)
```

## API Reference

Full collection: **[Postman documentation](https://documenter.getpostman.com/view/28591712/2sB2qak2v6)**. OpenAPI specs are in `docs/`. Most endpoints expect a JWT bearer token.

### .NET API (`https://lifeguard-hiij.onrender.com`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| POST | `/api/Account/register` | Register |
| POST | `/api/Account/login` | Log in |
| POST | `/api/Account/VerifyOTP`, `/api/Account/ResendOTP` | Email OTP verification |
| POST | `/api/Account/forgot-password`, `/api/Account/ResetPassword` | Password reset |
| POST | `/api/Account/CompleteProfile` | Complete profile |
| GET | `/api/Account/{id}`, `/api/Account/GetProfile/{id}` | Account / profile |
| DELETE | `/api/Account/{id}` | Delete account |
| GET | `/api/Account/google-login`, `/api/Account/signin-google` | Google OAuth |
| GET / POST / DELETE | `/{id}/photo` | Profile photo |
| GET | `/api/HealthReport` | Health report |

### Node.js API (`https://lifeguard-node.onrender.com`)

| Area | Endpoints |
|------|-----------|
| Memos | `GET/POST /api/memos`, `PUT/DELETE /api/memos/:id`, `PUT /api/memos/:id/done`, `GET /api/memos/undone/count` |
| Emergency contacts | `GET/POST /api/emergency-contacts`, `PUT/DELETE /api/emergency-contacts/:id`, `GET /api/emergency-contacts/verify`, `POST /api/emergency-contacts/alert`, `POST /api/emergency-contacts/test-alert/:id`, `GET /api/emergency-contacts/alerts` |
| Emergency preferences | `GET/PUT /api/emergency-preferences` |
| Health metrics | `GET /api/health-metrics/latest`, `POST /api/health-metrics/save`, `GET /api/health-metrics/history` |
| Medications | `GET /api/medications`, `POST /api/medications/add`, `PUT/DELETE /api/medications/:id`, `POST /api/medications/track`, `GET /api/medications/compliance`, `GET /api/medications/emergency/:userId` |
| Exercise | `GET /api/exercise/stats`, `POST /api/exercise/complete`, `POST /api/exercise/goals`, `GET /api/exercise/stats/history`, `GET /api/exercise/stats/calories`, `GET /api/exercise/stats/streak` |
| Calories | `POST /api/calories/calculate` |
| Health tips | `GET /api/health-tips`, `GET /api/health-tips/topics`, `GET /api/health-tips/topic/:id` |
| Sounds | `POST /api/freesound/audio-proxy`, `POST /api/favorite-sounds`, `GET /api/favorite-sounds/:userId`, `DELETE /api/favorite-sounds/:userId/:soundId` |
| Voice commands | `POST /api/voice-commands/process`, `POST /api/voice-commands/emergency`, `GET /api/voice-commands/commands` |
| Settings | `GET/PUT /api/settings`, `GET/PUT /api/user-preferences/notifications`, `POST /api/user-preferences/notifications/test` |

### RAG service

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/upload` | Upload a PDF for indexing |
| POST | `/api/ask` | Ask a question about uploaded PDFs |

## Screenshots

### Web dashboard

<div align="center">
  <img src="./docs/images/web-dashboard.png" alt="Main dashboard" width="700"/>
</div>

### Device dashboard (live BLE data)

<div align="center">
  <img src="docs/images/device-dashboard.jpg" alt="Device dashboard" width="700"/>
</div>

### Analytics

<div align="center">
  <img src="./docs/images/analytics.jpg" alt="Analytics" width="700"/>
</div>

### Health report

<div align="center">
  <img src="./docs/images/health-report.PNG" alt="Health report" width="700"/>
  <p><em>The vitals section (heart rate, blood pressure) currently uses generated sample values.</em></p>
</div>

### Pollution map

<div align="center">
  <img src="./docs/images/pollution-tracker.PNG" alt="Pollution map" width="700"/>
</div>

### Emergency contacts

<div align="center">
  <img src="./docs/images/emergency-contacts.PNG" alt="Emergency contacts" width="700"/>
</div>

### Health tips

<div align="center">
  <img src="./docs/images/health-tips.PNG" alt="Health tips" width="700"/>
</div>

### Exercise routines

<div align="center">
  <img src="./docs/images/exercise-routines.PNG" alt="Exercise routines" width="700"/>
</div>

### Health metrics calculator

<div align="center">
  <img src="./docs/images/health-metrics.PNG" alt="Health metrics calculator" width="700"/>
</div>

### Wellness hub

<div align="center">
  <img src="./docs/images/wellness-hub.PNG" alt="Breathing exercises" width="700"/>
  <img src="./docs/images/meditation.PNG" alt="Meditation" width="700"/>
  <img src="./docs/images/zen-sounds.PNG" alt="Ambient sounds" width="700"/>
</div>

### Notes, profile and help

<div align="center">
  <img src="./docs/images/notes.PNG" alt="Notes" width="700"/>
  <img src="./docs/images/profile.PNG" alt="Profile" width="700"/>
  <img src="./docs/images/help.PNG" alt="Help" width="700"/>
</div>

### Implementation timeline

<div align="center">
  <img src="docs/images/implementation-timeline.png" alt="Implementation timeline" width="800"/>
</div>

## Live Deployment

| Component | URL |
|-----------|-----|
| Web app | https://lifeguard-vert.vercel.app |
| .NET API | https://lifeguard-hiij.onrender.com |
| Node.js API | https://lifeguard-node.onrender.com |
| Mobile app | Build from source (see [Getting Started](#7-mobile-app)) |

## Team

### Developers

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/evansachie">
        <img src="https://github.com/evansachie.png" width="150px;" alt="Evans Acheampong"/>
        <br />
        <sub><b>Evans Acheampong</b></sub>
      </a>
      <br />
      <strong>Full Stack & Hardware Lead</strong>
      <br />
      <em>University of Ghana</em>
      <br /><br />
      <ul align="left">
        <li>Hardware integration and sensor work</li>
        <li>Firmware development (Arduino/C++)</li>
        <li>Frontend development (React, Flutter)</li>
        <li>Node.js backend services</li>
        <li>UI design and testing</li>
        <li>Documentation and project management</li>
      </ul>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/mikkayadu">
        <img src="https://github.com/mikkayadu.png" width="150px;" alt="Michael Adu-Gyamfi"/>
        <br />
        <sub><b>Michael Adu-Gyamfi</b></sub>
      </a>
      <br />
      <strong>Backend & ML Lead</strong>
      <br />
      <em>University of Ghana</em>
      <br /><br />
      <ul align="left">
        <li>Backend development (.NET, PostgreSQL)</li>
        <li>Edge Impulse model and on-device inference</li>
        <li>Firmware integration</li>
        <li>Authentication and security (JWT, OAuth, AES-encrypted OTP secrets)</li>
        <li>Firebase real-time data</li>
        <li>RAG document Q&A service</li>
      </ul>
    </td>
  </tr>
</table>

### Advisors

- **Dr. Percy Okae**, Project Supervisor, Department of Computer Engineering, University of Ghana
- **Chiratidzo Matowe**, Project Advisor, University of Ghana
- **Marvin Rotermund**, Ambassador, Edge Impulse Embedded Learning Challenge

## Contributing

Issues and pull requests are welcome. Please open an issue to discuss larger changes before submitting a PR.

## License

The code in this repository is released under the [MIT License](LICENSE). The Edge Impulse project is published under the 3-Clause BSD license.

### Citation

```bibtex
@misc{lifeguard2025,
  title  = {LifeGuard: Wearable Health and Environmental Monitoring System},
  author = {Acheampong, Evans and Adu-Gyamfi, Michael Kwabena},
  year   = {2025},
  note   = {Undergraduate project, Department of Computer Engineering, University of Ghana},
  url    = {https://github.com/evansachie/LifeGuard}
}
```

### Acknowledgments

- University of Ghana, Department of Computer Engineering
- Dr. Percy Okae, Chiratidzo Matowe, and Marvin Rotermund / Edge Impulse
- The authors of the public fall-detection dataset used to train the model
- Arduino and Bosch Sensortec for the Nicla Sense ME platform and libraries
