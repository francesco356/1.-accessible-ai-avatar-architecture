
# Accessible AI Avatar & Human-in-the-Loop Control Layer
**Author & Principal Architect:** Francesco Santo Giunta  
**Date:** December 2026  
**Contact:** fra2171972 [at] gmail.com *(Working language: Italian only / Lingua di lavoro: solo italiano)*  
**License:** Apache 2.0 / Creative Commons Attribution 4.0 (CC-BY 4.0) — *Mandatory formal attribution to Francesco Santo Giunta required in all derivative works, documentation, and credits.*

---

## 1. Vision & Objective
Modern smartphones and personal computers rely on complex menus and nested interfaces that exclude older adults, children, people with disabilities, and non-technical users.  

This open-source architectural specification defines a **conversational, locally generated AI Avatar Abstraction Layer** designed to run on NPU-equipped smartphones and PCs (such as **Volla Supportive Intelligence** and open Linux/Android platforms). Instead of navigating menus, the user speaks naturally with a personalized on-screen Avatar that guides them step by step and executes actions only under strict human-in-the-loop confirmation.

---

## 2. Core Architectural Pillars (Modules 1–4)

### Module 1: Local Avatar Customization & 3-Button Human Control
* **On-Device Avatar Creation (Onboarding & Settings):** No single forced mascot (a simple stylized rabbit such as *Bax Banny* serves strictly as a demonstrative example). During initial setup or anytime in Settings, the user creates their own Avatar locally on the device's NPU—choosing appearance (human, stylized, animal guide), voice tone, speech speed, and simplification level.
* **Transparent Visual Execution (Anti-Black-Box UI):** The Avatar highlights target buttons on screen or mirrors target apps inside a Picture-in-Picture (PiP) preview before acting.
* **Deterministic 3-Button Control:** Every real action pauses for explicit touch or voice confirmation:
  * **PROCEED:** Executes the single previewed step.
  * **CANCEL:** Immediately aborts the operation and clears working buffers.
  * **GO BACK:** Reverts the last atomic step.
* **Zero-Trust Local Security:** 100% local NPU/CPU inference by default, continuous multimodal owner verification (fingerprint, local facial presence, voiceprint/VAD), automatic system restore points on PCs, and behavioral threat shielding.

### Module 2: Delegated Governance, Family Assistance & Autonomous SOS
* **Seniors & Persons with Disabilities (Co-Management):** Encrypted Agent-to-Agent (A2A) bridge allowing a pre-authorized family member to view the screen and stage actions remotely, while the final **PROCEED** button always stays with the device owner.
* **Minors & Parents (Edge AI Guardian):** Cryptographic parental lock over app installations and real-time offline Edge AI filtering against harmful media.
* **Autonomous Multi-Tier SOS:** Voice, hardware-button, or fall-triggered emergency escalation to family, doctors, or public emergency services (112/118).

### Module 3: Consent-Driven Semantic File Archiving
* Local NPU OCR and classification of photos, school homework, and medical reports into organized folders, with user-confirmed calendar reminders and follow-up actions.

### Module 4: Distributed Learning, Co-Creation & Federated NPU Grid
* **Experiential Learning:** Opt-in, privacy-preserving assimilation of anonymized interaction patterns across generations.
* **Interdisciplinary Conferencing:** Real-time voice-to-voice translation and cognitive mediation between scientists/specialists and non-technical innovators, plus asynchronous background simulations between sessions.
* **Green Standby Compute:** Opt-in contribution of idle/charging NPU capacity for scientific workloads with user incentives, paired with a dual-tier hardware-subsidized sustainability model.

---

## 3. Hardware Requirements & Local Agent Capacity (Version 1 MVP)
A single local LLM engine serves hundreds of lightweight modular agents stored at rest in flash memory and activated sequentially only when needed (with local caching of frequent workflows).

| Platform | Minimum Specs (RAM / NPU) | Stored Agents | Active Concurrent Agents | Local Autonomy vs. Cloud (BYOK) |
|---|---|---|---|---|
| **AI Smartphone** | 12–16 GB RAM, 45+ TOPS NPU | Hundreds (lightweight modules) | 2–4 agents (Voice, UI Vision, 3B–8B LLM) | **95% local:** voice, WhatsApp, medical OCR, folders, SOS. Cloud on demand only. |
| **AI-Native PC / Laptop** | 32–64 GB Unified RAM, 50–100+ TOPS NPU | Thousands | 6–12+ agents (Avatar, Files, Browser, 14B–32B LLM) | **98% local:** office tasks, OS tutoring, live translation, multitasking. |
| **Dedicated AI Workstation** | 128+ GB RAM, dedicated NPU/GPU | Unlimited | Dozens of agents (70B+ LLM) | **Near 100% local:** scientific simulations, deep research, conferencing. |

*Cloud Offload (BYOK - Bring Your Own Key):* Triggered **only upon explicit user consent**.

---

## 4. How to Collaborate
Developers working on **Python, Linux/Ubuntu Touch, Android/AOSP, Qt/QML, and local NPU inference** are welcome to open Issues or Pull Requests to build the Version 1 MVP (Voice + Avatar Overlay + 3-Button Control) on top of open-source local agent frameworks.
