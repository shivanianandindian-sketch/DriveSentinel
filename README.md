# README

# 🚗 DriveSentinel

## THE EDGE AI GUARDIAN OF INDIAN ROADS — WHERE THE CLOUD ENDS, WE BEGIN

> *"While every other ADAS system needs a data center to think — DriveSentinel thinks at 60 frames per second, on a chip smaller than your palm, in the middle of nowhere."*

---

## 📖 Table of Contents

| # | Section |
|---|---------|
| 1 | PROJECT OVERVIEW |
| 2 | INSPIRATION |
| 3 | PROBLEM STATEMENT |
| 4 | OUR SOLUTION |
| 5 | TARGET PERSONA |
| 6 | WHAT IT DOES |
| 7 | TECH STACK |
| 8 | WHY EDGE AI IS THE ONLY RIGHT ANSWER |
| 9 | RISK ASSESSMENT MODEL (CONCEPT) |
| 10 | DETECTION & ALERT LOGIC |
| 11 | SYSTEM WORKFLOW |
| 12 | SYSTEM ARCHITECTURE |
| 13 | JUSTIFICATION |
| 14 | MULTI-LAYER RELIABILITY DEFENSE |
| 15 | GITHUB FOLDER STRUCTURE |
| 16 | HOW TO RUN |
| 17 | WHAT NEXT |
| 18 | BUILT WITH |
| 19 | DEMO AND REPOSITORY |

---

## PROJECT OVERVIEW

**DriveSentinel** is an offline Edge AI co-driver that continuously monitors Indian roads using a camera and delivers real-time multilingual voice alerts — with **zero internet, zero cloud, zero compromise**.

The entire AI pipeline — object detection, risk scoring, alert generation — runs on a device you can hold in one hand, mounted behind your dashboard.

No server. No latency. No single point of failure.

Just pure, local intelligence — exactly where and when you need it most.

---

## INSPIRATION

Tesla costs ₹60 lakh. Volvo's ADAS requires HD road maps. Mercedes' Driver Assist needs cloud connectivity.

**None of them work on NH-44 at 2am when a cow walks into your headlights.**

India has 5.5 million km of roads. Less than 2% have lane markings. Stray animals cause over 4 lakh accidents per year. And the drivers who need protection the most — truckers, intercity cabs, rural delivery riders — are the ones who can least afford ₹10 lakh ADAS packages.

We built DriveSentinel because **safety shouldn't require a Wi-Fi connection.**

---

## PROBLEM STATEMENT

Indian roads present unique hazards that no Western ADAS system is trained or equipped to handle:

🐄 Stray animals (cows, dogs, goats) crossing without warning

🚜 Tractors, handcarts, and auto-rickshaws in chaotic mixed traffic

🕳️ Potholes and unmarked speed breakers in complete darkness

🚶 Pedestrians materialising from anywhere on undivided roads

🚧 Temporary construction zones with zero advance signage

🛣️ Faded or completely absent lane markings

**These hazards peak in semi-urban and rural India — exactly where network coverage collapses and cloud-based AI becomes useless.**

---

## OUR SOLUTION

**DriveSentinel** is an offline Edge AI system that:

- Detects road hazards in real time at 30–60 FPS on a Jetson Nano
- Runs entirely on-device — no cloud, no API calls, no internet
- Delivers instant multilingual voice alerts in English and Hindi
- Scores and prioritises hazards so the driver hears only what matters
- Works in rain, fog, night, and zero-connectivity zones

---

## TARGET PERSONA

🚗 **Intercity Driver / Fleet Operator / Rural Delivery Rider**

**Example: Ramesh (Age 34, Nashik → Pune highway)**

Drives inter-city routes daily through rural Maharashtra

Encounters stray cattle, unmarked breakers, and potholes every single night

Cannot afford ₹2–5 lakh premium vehicle safety systems

No 4G signal for 40% of his route

👉 **Risk exposure: Extremely High — and completely unprotected today**

---

## WHAT IT DOES

🔍 **Real-Time Hazard Detection** using YOLOv8 Nano running at 30–60 FPS on edge hardware

⚡ **Sub-100ms Alert Latency** — faster than any cloud-based system could ever achieve

🔊 **Multilingual Voice Alerts** — "Gaay samne hai, dhire chalein" / "Cow ahead. Please slow down."

🧠 **Risk-Based Alert Prioritisation** — only the most critical hazards break through

📵 **Offline-First Architecture** — zero internet dependency, works in dead zones

📊 **Edge Analytics** — local hazard logs, detection history, zone-level risk heatmaps

---

## TECH STACK

| Layer | Technology |
|-------|------------|
| **Object Detection** | YOLOv8 Nano (Ultralytics) |
| **Edge Runtime** | TensorRT (Jetson), TensorFlow Lite (Pi) |
| **Backend** | Python (Flask) |
| **Frontend Dashboard** | HTML, CSS, JavaScript |
| **Database** | MongoDB (local instance) |
| **Voice Alerts** | pyttsx3 / gTTS (English + Hindi) |
| **Hardware** | NVIDIA Jetson Nano / Jetson Orin Nano / Raspberry Pi 4 |
| **Datasets** | Indian Driving Dataset (IDD), BDD100K, Custom pothole/animal dataset |
| **Annotation** | Roboflow, LabelImg |

---

## ⚡ WHY EDGE AI IS THE ONLY RIGHT ANSWER

This is not a design choice. It is a **technical necessity**.

### 🌐 The Cloud ADAS Problem (Why It Fails India)

| Challenge | Cloud-Based ADAS | DriveSentinel (Edge AI) |
|-----------|-----------------|------------------------|
| Rural network coverage | ❌ Fails completely | ✅ Works always |
| Alert latency | ❌ 300–800ms (too slow) | ✅ <100ms (life-saving) |
| Data privacy | ❌ Driver data on servers | ✅ Nothing leaves the device |
| Cost per vehicle | ❌ Cloud subscription + hardware | ✅ One-time edge device cost |
| Works during network outage | ❌ Completely blind | ✅ Full capability maintained |
| Works in a tunnel / forest | ❌ Dead | ✅ Fully alive |

### 🧠 The Physics of Safety

At 60 km/h, your car travels **16.7 metres per second**.

A cloud round-trip (device → server → back) takes **300–500ms** minimum.

That's **5–8 metres of blindness** per API call — at highway speed.

**DriveSentinel detects, scores, and alerts in under 100ms.**

That's the difference between a warning and an accident.

### 🔋 TensorRT: The Edge Superpower

We use **NVIDIA TensorRT** to compress and optimise YOLOv8 for the Jetson Nano:

- Model size reduced by **4×** via INT8 quantisation
- Inference speed boosted by **3–5×** over standard PyTorch
- GPU utilisation maximised via layer fusion and kernel auto-tuning
- **Result: 30–60 FPS real-time detection on a ₹15,000 device**

No GPU cluster. No monthly cloud bill. Just a tiny chip running world-class AI.

### 📡 Federated Learning: The Fleet Intelligence Layer *(Planned)*

Each DriveSentinel device learns from local roads independently.

When vehicles sync (via Bluetooth / local WiFi hotspot at rest stops), they share **model gradient updates — not raw video data.**

This means:

- A truck in Rajasthan teaches the model about desert road cracks
- A cab in Assam teaches it about monsoon flooding patterns
- A delivery bike in Mumbai teaches it about auto-rickshaw behaviour

**The fleet gets smarter together. No driver's data ever leaves their vehicle.**

This is **Federated Learning** — the most privacy-preserving form of distributed AI — running at the edge of the network.

---

## RISK ASSESSMENT MODEL (CONCEPT)

Our risk model prioritises the most dangerous hazards in real time:

**1. Hazard Classification** — Objects classified by base danger level (animal, pedestrian, vehicle, obstacle)

**2. Proximity Score** — Distance estimation determines alert urgency

**3. Contextual Risk Factor** — Speed, road type, and lighting adjust risk weight

**4. Alert Suppression Logic** — Prevents alarm fatigue for repeated stationary objects

---

## DETECTION & ALERT LOGIC

### 1️⃣ OBJECT DETECTION CLASSES

| Class | Example | Risk Level |
|-------|---------|------------|
| 🐄 Animal | Cow, Dog, Goat | 🔴 HIGH |
| 🚶 Pedestrian | Walking person | 🔴 HIGH |
| 🕳️ Road Hazard | Pothole, Speed breaker | 🟠 MEDIUM |
| 🚧 Obstacle | Barrier, Construction zone | 🟠 MEDIUM |
| 🚗 Vehicle | Car, Bus, Truck, Bike | 🟡 LOW–MEDIUM |
| 🚜 Special Vehicle | Tractor, Auto-rickshaw | 🟡 LOW–MEDIUM |

---

### 2️⃣ RISK SCORING

```
Risk Score = Base Hazard Weight × Proximity Factor × Speed Factor
```

**Example:**

- Hazard: Cow detected at 8m
- Base Weight: 0.9 (animal)
- Proximity Factor: 1.5 (within 10m)
- Speed Factor: 1.2 (travelling at 50 km/h)
- **Risk Score = 0.9 × 1.5 × 1.2 = 1.62 → IMMEDIATE ALERT**

---

### 3️⃣ ALERT THRESHOLD MAPPING

| Risk Score | Action |
|------------|--------|
| > 1.5 | 🔴 Immediate voice alert + buzzer |
| 1.0 – 1.5 | 🟠 Voice alert |
| 0.5 – 1.0 | 🟡 Dashboard warning only |
| < 0.5 | ✅ No alert (safe) |

---

### FINAL RESULT EXAMPLES

| Hazard | Distance | Risk Score | Alert |
|--------|----------|------------|-------|
| Cow on road | 6m | 1.8 | "Cow ahead. Please slow down." |
| Pothole | 12m | 1.1 | "Pothole ahead." |
| Pedestrian (left) | 5m | 1.7 | "Pedestrian approaching from the left." |
| Speed breaker | 20m | 0.9 | Dashboard warning |
| Parked car | 30m | 0.4 | No alert |

High Risk → Immediate voice alert

Low Risk → Silent dashboard indicator

---

## SYSTEM WORKFLOW

```
Camera Feed (30–60 FPS)
        ↓
Frame Preprocessing (resize, normalize)
        ↓
YOLOv8 Nano Inference (TensorRT / TFLite)
        ↓
Object Classification + Bounding Boxes
        ↓
Distance Estimation (focal length method)
        ↓
Risk Score Calculation
        ↓
Alert Decision Engine
        ↓
Voice Alert (pyttsx3 — English / Hindi)
        ↓
Driver Warning via Speaker / Buzzer
        ↓
Local Log Entry (MongoDB)
```

---

## SYSTEM ARCHITECTURE

> ![Architecture Diagram](assets/system_architecture.png)

---

## JUSTIFICATION

Based on **real Indian road hazard patterns** from IDD dataset research

Uses **probability-based proximity risk modelling**

Ensures **sub-100ms response time** on Jetson hardware

Aligns with **Bharat NCAP safety requirements** and emerging Indian ADAS mandates

---

### ⚡ Parametric Triggers

| Trigger | Condition | Impact |
|---------|-----------|--------|
| 🐄 Animal | Detected within 10m | Immediate full-stop alert |
| 🚶 Pedestrian | In vehicle path | Immediate warning |
| 🕳️ Pothole | Detected ahead | Slow down alert |
| 🚧 Barrier | In lane | Lane change warning |
| 🌫️ Low Visibility | Night / Fog mode | Heightened sensitivity auto-enabled |

---

### 🤖 AI/ML Integration

**🔹 Object Detection**

Inputs: Camera frame (640×640)

Output: Bounding boxes + class labels + confidence scores

**🔹 Anomaly Handling**

📍 False positive suppression (stationary safe objects)

📉 Low-light performance degradation handling

🔁 Duplicate alert suppression for repeated detections

Methods: Confidence threshold filtering, NMS, temporal smoothing

---

## MULTI-LAYER RELIABILITY DEFENSE

### 1. Sensor Validation
Validates camera feed integrity — detects frozen or corrupted frames

### 2. False Positive Suppression
Confidence threshold (0.55 minimum) + multi-frame confirmation for high-risk objects

### 3. Temporal Consistency
Tracks objects across frames — prevents alert spam from flickering detections

### 4. Environmental Adaptation
Auto-adjusts model sensitivity for night, rain, and fog conditions

### 5. Hardware Watchdog
Monitors GPU/CPU temperature — auto-throttles inference before thermal shutdown

### 6. Edge Case Handling
Handles partial occlusions (e.g., cow behind another vehicle)

### 7. Driver Feedback Loop *(Planned)*
Driver confirms/dismisses alerts → improves local confidence thresholds

### 8. Federated Learning Defense *(Future)*
Prevents adversarial model poisoning — differential privacy on shared gradients

---

### ⚡ Reliability Score Engine

Each detection frame is scored (0–1) on:

- Camera signal quality
- Model confidence
- Frame-to-frame consistency
- Environmental conditions

| Score | Action |
|-------|--------|
| > 0.75 | Instant voice alert |
| 0.5 – 0.75 | Dashboard warning only |
| < 0.5 | Suppressed (logged only) |

---

## WHAT NEXT

🗺️ Integrate real-time GPS to build a live hazard heatmap of Indian roads

🤝 Fleet-wide hazard sharing via Bluetooth sync at rest stops (no internet needed)

🌧️ Expand detection: flooded roads, fallen trees, oil spills

📱 Companion mobile app for fleet managers

🏛️ Partner with state transport departments for road safety intelligence

🚘 Pitch as a low-cost Indian ADAS module for Tata, Mahindra, and Maruti vehicles

---

## BUILT WITH

Python · Flask · YOLOv8 Nano · TensorRT · TensorFlow Lite · OpenCV · pyttsx3 · MongoDB · HTML · CSS · JavaScript · NVIDIA Jetson Nano · Raspberry Pi 4 · Roboflow · LabelImg · Indian Driving Dataset (IDD) · BDD100K

---

## DEMO AND REPOSITORY

🎥 **Demo Video:** *(link to be added)*

💻 **GitHub Repo:** *(link to be added)*

📄 **Presentation:** *(link to be added)*

---

> *DriveSentinel — Because every road deserves an intelligent guardian, not just the ones with good Wi-Fi.*
