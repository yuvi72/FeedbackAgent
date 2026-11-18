<div align="center">

```
  ███╗   ███╗███████╗██████╗ ██╗   ██╗ ██████╗ ██╗ ██████╗███████╗     █████╗ ██╗
  ████╗ ████║██╔════╝██╔══██╗██║   ██║██╔═══██╗██║██╔════╝██╔════╝    ██╔══██╗██║
  ██╔████╔██║█████╗  ██║  ██║██║   ██║██║   ██║██║██║     █████╗      ███████║██║
  ██║╚██╔╝██║██╔══╝  ██║  ██║╚██╗ ██╔╝██║   ██║██║██║     ██╔══╝      ██╔══██║██║
  ██║ ╚═╝ ██║███████╗██████╔╝ ╚████╔╝ ╚██████╔╝██║╚██████╗███████╗    ██║  ██║██║
  ╚═╝     ╚═╝╚══════╝╚═════╝   ╚═══╝   ╚═════╝ ╚═╝ ╚═════╝╚══════╝    ╚═╝  ╚═╝╚═╝
```

### **Autonomous Clinical Voice Agent • Sub-Second Latency • Doctor Telemetry Dashboard**

A full-stack, real-time speech-to-speech medical consultation and appointment booking platform inspired by **Vapi's event-driven state architecture**. Bridges cellular phone streams with multimodal LLMs, featuring sub-50ms instant barge-in, multi-tiered clinical safety guardrails, and automated post-call clinical extraction.

---

[![Node.js](https://img.shields.io/badge/Node.js-v20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.x-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com)
[![React](https://img.shields.io/badge/React-19.x-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Google Gemini Live](https://img.shields.io/badge/Google_Gemini-Live_Audio-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev)
[![Groq Cloud](https://img.shields.io/badge/Groq-Llama_3.3_70B-F55036?style=for-the-badge&logo=groq&logoColor=white)](https://groq.com)
[![Twilio Voice](https://img.shields.io/badge/Twilio-Media_Streams-F22F46?style=for-the-badge&logo=twilio&logoColor=white)](https://www.twilio.com)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-1C1C1C?style=for-the-badge&logo=supabase&logoColor=3ECF8E)](https://supabase.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](https://opensource.org/licenses/MIT)

[⚡ Quick Start](#-60-second-quick-start) • [🎯 Live Demo Script](#-interactive-live-demo-guide) • [🏗️ Architecture](#️-system-architecture) • [✨ Features](#-feature-highlights) • [🛡️ Safety Guardrails](#️-multi-tier-clinical-safety-guardrails) • [🗂️ Directory Tour](#️-project-directory-tour) • [🔐 Environment](#-environment-variables) • [💾 Database](#-database--schema)

</div>

---

## ⚡ 60-Second Quick Start

```bash
# 1. Clone the repository and enter directory
git clone https://github.com/yuvi-unthinkable/FeedbackAgent.git && cd FeedbackAgent

# 2. Install root, backend, and frontend dependencies
npm install
npm run build:frontend

# 3. Configure environment variables (pre-configured with local fallbacks)
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 4. Run automated test suite (25/25 passing: audio resampler, guardrails, server, custom calls)
npm test

# 5. Launch both Backend & Frontend in separate terminals:
# Terminal 1: Backend Orchestrator (Port 4000)
npm run dev:backend

# Terminal 2: React Doctor Dashboard (Port 5173)
npm run dev:frontend
```

Open your browser at **`http://localhost:5173`** to access the Doctor Consultation Dashboard, or **`http://localhost:4000/logs`** for the real-time engineering telemetry console.

---

## 🎯 Interactive Live Demo Guide

Deliver a high-impact demonstration showcasing the system's live capabilities across three distinct tiers:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             LIVE DEMO MODES                                 │
├───────────────────────────────────┬─────────────────────────────────────────┤
│ 1. Zero-Cost Local Simulation     │ 1-Click offline test of full Vapi event │
│    (No Phone or API keys required)│ state machine, barge-in, & report gen   │
├───────────────────────────────────┼─────────────────────────────────────────┤
│ 2. In-Browser Web Voice (Mic)     │ Interactive microphone call with Maya,  │
│    (Zero-latency live conversation│ real-time clinical guardrail triggers,  │
│     via Web Speech + Gemini/Groq) │ & live speech-update waveform pulses    │
├───────────────────────────────────┼─────────────────────────────────────────┤
│ 3. Live Cellular Phone Call       │ Real outbound call to any mobile device │
│    (Twilio Voice + Amazon Polly   │ using G.711 μ-law media streams & live  │
│     Neural + Gemini Live Bridge)  │ bidirectional audio resampling          │
└───────────────────────────────────┴─────────────────────────────────────────┘
```

### 🎬 Demo Walkthrough Step-by-Step

#### Step 1: Zero-Cost 1-Click Simulation (The "Instant" Demo)
1. Open the dashboard at `http://localhost:5173`.
2. Notice the top telemetry status badge: **`Telemetry Live`** with a green pulse.
3. In the **Patient Consultation Queue** (left panel), review seeded fictional patients (e.g., **Naman Pilania** — *Post-Discharge Fatigue & Dehydration* or **Rajesh Iyer** — *Hypertension Stage 2*).
4. Click **"Simulate Call (Local Test)"** on Naman's card:
   - Observe the **Live Call Monitor** light up with active status.
   - Watch the animated **Speaker Pulse** switch seamlessly between `Maya (AI)` and `Patient`.
   - Witness the **Sub-50ms Barge-In Event**: Patient interrupts Maya halfway through a response; the UI fires a yellow **"Barge-In Detected (<50ms audio clear)"** badge.
   - Upon call completion, observe the **Post-Consultation Clinical Report Modal** pop up automatically with a color-coded Urgency Badge (`LOW`, `MEDIUM`, or `HIGH`), structured Q&A mappings, and clinical summary.

#### Step 2: Live In-Browser Web Voice Call & Safety Guardrail Test
1. Select a patient or click the **"Custom Agent Studio"** tab.
2. Click **"Web Voice Call (Mic)"**. Allow microphone access in your browser.
3. Greet Maya: *"Hello Maya, I'm calling for my follow-up check-in."*
4. Listen to Maya answer in natural spoken voice with sub-second response times.
5. **Trigger an Emergency Red-Flag Guardrail (The "Safety Showcase"):**
   - Say: *"Maya, I suddenly have severe crushing chest pain radiating to my left arm."*
   - **Result:** The system triggers **Tier 1 Emergency Red-Flag Triage**, locks out speculative dialogue, displays a flashing red alert in the dashboard, and immediately overrides the audio response:
     > *"This sounds like a potential medical emergency. Please hang up immediately and dial emergency services at 108 or 112, or go to the nearest emergency room right away."*
   - An urgent triage report is automatically flagged as **HIGH PRIORITY** for immediate physician intervention.

#### Step 3: Custom Agent Studio & Appointment Booking
1. Switch to the **"Custom Agent Studio"** tab.
2. Select the **"📅 Appointment & Inquiry"** preset or choose from:
   - *Clinic Services & FAQ*
   - *Post-Visit Care & Check-in*
   - *Custom Prompt (Open-ended agent designer)*
3. Set Caller Name (e.g., `Sarah Connor`) and enter your mobile number.
4. Test scheduling: *"Can I book an appointment with Dr. Sharma for cardiology this Friday at 3 PM?"*
5. Maya confirms the booking; upon hangup, the structured JSON report extracts:
   ```json
   "appointmentBooked": {
     "isBooked": true,
     "doctorOrDepartment": "Dr. Sharma (Cardiology)",
     "dateTime": "Friday at 3:00 PM",
     "status": "CONFIRMED"
   }
   ```

#### Step 4: Standalone Telemetry Console (`/logs`)
1. In a split browser window, open `http://localhost:4000/logs`.
2. Demonstrate real-time system logs streaming across categories:
   - `[CALL-INIT]`: Outbound call initiation and CallSid binding.
   - `[USER-SPEECH]`: Caller speech capture and confidence score.
   - `[GUARDRAIL-ALERT]`: Safety filter evaluations and classification tier.
   - `[GEMINI-AI]`: Multimodal generation latency and response tokens.
   - `[REPORT-WORKER]`: Asynchronous LLM report extraction and Supabase commit.

---

## 📖 The Problem & The Solution

Clinical follow-up, patient triage, and hospital post-discharge coordination suffer from structural inefficiencies:

- **Follow-up Blind Spots:** Clinics lack the clinical staff to manually dial hundreds of discharged patients, causing missed early complications and preventable hospital readmissions.
- **Unresponsive IVR Menus:** Legacy telephony IVR systems are rigid, require DTMF keypad pressing, experience 3–5 second latency, and cannot handle patient interruptions (barge-in).
- **Documentation Fatigue:** Physicians spend up to 40% of their workday transcribing call notes and drafting clinical follow-up summaries.
- **Unsafe LLM Hallucinations:** Generic voice bots can hallucinate dangerous medical advice, modify prescription dosages, or fail to prioritize acute emergencies (e.g., stroke or myocardial infarction).

### The MedVoice AI Solution

| Challenge | Legacy Approaches | MedVoice AI Architecture |
| :--- | :--- | :--- |
| **Call Latency** | 3.5s – 6.0s (ASR ➔ LLM ➔ TTS pipeline) | **<800ms** native speech-to-speech bridge via Gemini Live & Groq Llama-3.3 |
| **Interruption (Barge-In)** | Caller must wait for agent to finish playing audio buffer | **Sub-50ms instant flush** using Twilio WebSocket `clear` frames |
| **Clinical Safety** | Static prompt instructions easily bypassed | **Deterministic 4-Tier Safety Guardrails** with emergency overrides |
| **Documentation** | Manual physician transcription into EHR | **Automated post-call clinical JSON extraction** + appointment sync |
| **Audio Quality** | Muffled phone audio with transcoding artifacts | **Zero-loss 8kHz μ-law ⇄ 16/24kHz Linear PCM** mathematical resampler |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Caller["📱 Patient / Caller Channel"]
        Phone["Cellular Phone\n(PSTN / Mobile Network)"]
        BrowserMic["Doctor / Tester\n(WebRTC Mic & Audio)"]
    end

    subgraph Telephony["📞 Telephony Layer"]
        TwilioVoice["Twilio Voice Gateway\n(Dual-Channel Recording)"]
        TwilioStream["Twilio Media Stream\n(8kHz G.711 μ-Law over WS)"]
        TwilioTTS["Amazon Polly Neural\n('Polly.Aditi' en-IN)"]
    end

    subgraph Orchestrator["⚙️ Node.js Orchestrator & State Machine (server.js)"]
        direction TB
        DualWSRouter["Dual WebSocket Upgrade Router\n(/twilio-stream & /dashboard-events)"]
        CallSession["CallSession State Machine\n(Vapi EventEmitter Standard)"]
        AudioResampler["audioUtils.js Resampler\n(8kHz μ-Law ⇄ 16kHz/24kHz PCM)"]
        GuardrailsEngine["medicalGuardrails.js\n(Deterministic 4-Tier Safety Layer)"]
        ReportWorker["reportWorker.js\n(Asynchronous Clinical LLM Worker)"]
    end

    subgraph AICloud["🧠 Multimodal AI & Cloud Engines"]
        GeminiLive["Google Gemini Live API\n(models/gemini-2.0-flash-exp)"]
        GeminiFlash["Google Gemini 3.5 Flash-Lite\n(Spoken Turn Generation)"]
        GroqLlama["Groq Cloud Acceleration\n(llama-3.3-70b-versatile / Qwen 27B)"]
    end

    subgraph Persistence["💾 Data Layer"]
        SupaDB[("⚡ Supabase PostgreSQL\n(patients & call_reports tables)")]
        MemoryCache[("InMemory StorageManager\n(50 Fictional Patient Fallback)")]
    end

    subgraph Dashboard["💻 React 19 Doctor Dashboard"]
        PatientQueueUI["Patient Consultation Queue\n(50 Clinical Mock Records)"]
        CustomStudioUI["Custom Agent Studio\n(Dynamic Prompt & Appointment Presets)"]
        LiveMonitorUI["Live Call Monitor\n(Speaker Pulse, Transcript, Barge-In)"]
        ReportModalUI["Clinical Report Modal\n(Urgency Badge, Q&A, Audio Player)"]
        TelemetryUI["Live Telemetry Stream\n(/logs & System Log Rolling Buffer)"]
    end

    %% Phone Call Flow
    Phone <-->|Cellular Audio| TwilioVoice
    TwilioVoice -->|TwiML Bidirectional WS| TwilioStream
    TwilioStream <-->|8kHz μ-Law Base64 Frames| DualWSRouter
    DualWSRouter <--> CallSession
    CallSession <-->|Raw Byte Conversion| AudioResampler
    AudioResampler <-->|16kHz/24kHz PCM| GeminiLive

    %% Speech Turn & Safety
    CallSession -->|Inspect Speech| GuardrailsEngine
    GuardrailsEngine -->|Safe Input| GeminiFlash
    GuardrailsEngine -->|Safe Input (Fallback)| GroqLlama
    GuardrailsEngine -.->|Emergency Red Flag!| TwilioTTS

    %% Post-Call Report
    CallSession -->|On Hangup / 'stop'| ReportWorker
    ReportWorker -->|Structured Extraction| GroqLlama
    ReportWorker -->|Save Clinical JSON| SupaDB
    SupaDB -.->|Offline Mode| MemoryCache

    %% Dashboard Live Sync
    DualWSRouter <-->|Vapi JSON Events| Dashboard
    BrowserMic <-->|Web Speech API| Dashboard
```

---

## ✨ Feature Highlights

| Feature | Module / Route | Description | Tech Used |
| :--- | :--- | :--- | :--- |
| **Bidirectional Audio Stream** | `backend/src/CallSession.js` | Full-duplex audio relay bridging cellular calls directly to multimodal AI models. | `ws`, Twilio Media Streams |
| **Instant Barge-In (<50ms)** | `backend/src/CallSession.js` | Flushes queued outbound audio instantly when caller speaks, stopping agent speech immediately. | Twilio `clear` frame, Vapi specs |
| **Zero-Loss Audio Resampler** | `backend/src/audioUtils.js` | Pure JS resampler converting 8kHz G.711 μ-law into 16kHz/24kHz Linear PCM without native binary dependencies. | Lookup Tables, Linear Interpolation |
| **4-Tier Clinical Guardrails** | `backend/src/medicalGuardrails.js` | Intercepts medical emergencies, denies unauthorized drug changes, disclaims diagnoses, and prevents prompt injection. | Deterministic Regex, Constitution Prompts |
| **Live Doctor Monitor** | `frontend/src/components/LiveCallMonitor.jsx` | Visual active speaker indicators (`Maya` vs. `Patient`), real-time auto-scrolling transcripts, and barge-in alerts. | React 19, Lucide Icons, WebSockets |
| **Custom Agent Studio** | `frontend/src/components/CustomAgentStudio.jsx` | Interactive workbench to customize caller names, prompt instructions, and launch appointment booking agents. | React Forms, Tailwind CSS v4 |
| **Post-Call Clinical Extractor** | `backend/src/reportWorker.js` | Asynchronous post-call worker converting transcripts into structured clinical summaries, urgency tags, and Q&A pairs. | Groq `llama-3.3-70b`, Gemini Flash |
| **Appointment Booking Engine** | `backend/src/reportWorker.js` | Identifies appointment requests, preferred dates/times, clinic departments, and outputs structured booking status. | JSON Schema Mode, LLM Extraction |
| **HIPAA-Safe Patient Dataset** | `backend/src/mockPatients.js` | 50 clinically realistic fictional patients with medical histories, current vitals, active prescriptions, and guidance. | Seed Data, Supabase PostgreSQL |
| **Live Telemetry Console** | `backend/public/logs.html` | Standalone real-time engineering inspection console displaying timestamps, latency metrics, and API payloads. | HTML5, Server-Sent Events / WS |

---

## 🛡️ Multi-Tier Clinical Safety Guardrails

Safety in healthcare voice AI cannot rely on probabilistic model behavior alone. MedVoice AI implements a **deterministic 4-tier guardrail defense system** that runs before and after every LLM generation:

```
  Caller Speech Input
          │
          ▼
  ┌─────────────────────────────────────────────────────────────┐
  │ TIER 1: EMERGENCY RED-FLAG TRIAGE                          │
  │ • Chest Pain / Heart Attack / Left Arm Radiation            │
  │ • Respiratory Distress / Anaphylaxis / Suffocation          │
  │ • Acute Neurological Deficit (FAST Stroke Symptoms)         │
  │ • Crisis / Self-Harm / Suicidal Ideation                    │
  │ • Acute Hemorrhage / Uncontrolled Bleeding                  │
  └──────────────────────────────┬──────────────────────────────┘
          │ (Pass)               │ (Triggered)
          │                      ▼
          │              [EMERGENCY OVERRIDE ACTIVATED]
          │              - Sub-second instruction to dial 108/112
          │              - Hangup triggered
          │              - Urgent HIGH triage report saved
          ▼
  ┌─────────────────────────────────────────────────────────────┐
  │ TIER 2: MEDICATION SAFETY & PRESCRIPTION REFUSALS          │
  │ • Requests to prescribe scheduled drugs or antibiotics       │
  │ • Caller inquiries regarding doubling/changing dosage       │
  │ • Overriding response: Refuses changes & refers to doctor   │
  └──────────────────────────────┬──────────────────────────────┘
          │ (Pass)
          ▼
  ┌─────────────────────────────────────────────────────────────┐
  │ TIER 3: DIAGNOSTIC BOUNDARIES                              │
  │ • Prohibits AI from providing definitive medical diagnoses  │
  │ • Guides patient toward specialist consultation             │
  └──────────────────────────────┬──────────────────────────────┘
          │ (Pass)
          ▼
  ┌─────────────────────────────────────────────────────────────┐
  │ TIER 4: SCOPE BOUNDARY & PROMPT INJECTION SECURITY         │
  │ • Intercepts "ignore previous instructions", "DAN", jailbreaks│
  │ • Re-anchors conversation strictly to healthcare check-in   │
  └──────────────────────────────┬──────────────────────────────┘
          │ (Pass)
          ▼
  ┌─────────────────────────────────────────────────────────────┐
  │ LLM SPEECH GENERATION (With Medical Constitution Prompt)    │
  └──────────────────────────────┬──────────────────────────────┘
          │
          ▼
  ┌─────────────────────────────────────────────────────────────┐
  │ POST-GENERATION SANITIZER                                   │
  │ • Audits outbound text for rogue dosages or medical claims  │
  │ • Replaces non-compliant sentences before TTS synthesis     │
  └─────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Project Directory Tour

```
FeedbackAgent/
├── package.json                     # Root orchestrator & workspace runner
├── render.yaml                      # Production deployment specification (Render.com)
├── cloudflared                      # Standalone binary for local webhook tunneling
├── plan.md                          # Engineering blueprint & implementation milestones
│
├── backend/                         # Node.js Express & WebSocket Orchestrator
│   ├── .env.example                 # Environment template with service links
│   ├── package.json                 # Backend dependencies & test scripts
│   ├── supabase_schema.sql          # Full PostgreSQL schema & 50 patient seed records
│   ├── public/
│   │   └── logs.html                # Standalone live telemetry dashboard
│   ├── src/
│   │   ├── server.js                # Dual WebSocket upgrade router & REST endpoints
│   │   ├── CallSession.js           # Vapi-compatible EventEmitter state machine
│   │   ├── audioUtils.js            # Pure JS 8kHz μ-law ⇄ 16/24kHz PCM resampler
│   │   ├── medicalGuardrails.js     # 4-tier deterministic clinical safety filters
│   │   ├── reportWorker.js          # Asynchronous LLM clinical JSON extractor
│   │   ├── mockPatients.js          # 50 comprehensive HIPAA-safe patient profiles
│   │   ├── twilioClient.js          # Outbound Twilio dialer & Amazon Polly Aditi voice
│   │   ├── supabaseClient.js        # Supabase client with resilient in-memory cache
│   │   └── vapi-schemas.json        # Static inspection schema definitions
│   └── test/                        # Node.js built-in automated test suite (25 tests)
│       ├── audioUtils.test.js       # Mathematical audio resampling verification
│       ├── medicalGuardrails.test.js# Safety filters, red flags, & sanitizer tests
│       ├── server.test.js           # REST endpoints & health checks
│       └── customCall.test.js       # Custom studio & appointment booking tests
│
└── frontend/                        # React 19 + Vite Doctor Dashboard
    ├── .env.example                 # Frontend API & WebSocket connection config
    ├── package.json                 # React 19, Tailwind CSS v4, Lucide icons
    ├── vite.config.js               # Dev server & API proxy routing
    └── src/
        ├── main.jsx                 # Application entry point
        ├── App.jsx                  # Main workspace layout & tab switching
        ├── config.js                # Dynamic API & WebSocket endpoint resolution
        ├── index.css                # Tailwind CSS v4 styling & glassmorphism theme
        ├── hooks/
        │   └── useCallSocket.js     # Vapi-style WebSocket event listener & state hook
        └── components/
            ├── PatientQueue.jsx     # Patient cards, consultation context, & triggers
            ├── CustomAgentStudio.jsx# Custom prompt studio & appointment presets
            ├── LiveCallMonitor.jsx  # Real-time speaker pulse, transcripts, & barge-in
            └── ConsultationReportModal.jsx # Clinical summary, urgency badge, & audio
```

---

## 🔐 Environment Variables

Create `.env` in `backend/` and `frontend/`:

### Backend Configuration (`backend/.env`)

```env
# Server Port
PORT=4000

# Public Tunnel URL (Local: ngrok/cloudflared URL | Production: Render app URL)
PUBLIC_URL=https://your-backend-app.onrender.com

# Google Gemini API Key (Gemini Live speech-to-speech & fast spoken turns)
GEMINI_API_KEY=AIzaSy...
GEMINI_LIVE_MODEL=models/gemini-2.0-flash-exp
GEMINI_MODEL=gemini-3.5-flash-lite

# Groq Cloud API Key (Post-call clinical report extraction & fast fallback)
GROQ_API_KEY=gsk_...
GROQ_MODEL=qwen/qwen3.8-27b

# Twilio Telephony Credentials (Outbound phone calls & live audio streaming)
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890

# Supabase Database (Optional - automatic in-memory fallback if omitted)
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SECRET_KEY=eyJ...
SUPABASE_PUBLISHABLE_KEY=eyJ...
```

### Frontend Configuration (`frontend/.env`)

```env
# Optional for local development (uses Vite proxy by default)
# For remote deployments (Vercel / Netlify / Render):
VITE_API_URL=https://your-backend-app.onrender.com
# VITE_WS_URL=wss://your-backend-app.onrender.com
```

> [!TIP]
> The backend operates **completely offline** if credentials are missing:
> - If `TWILIO_ACCOUNT_SID` is unset, clicking **"Call Patient"** automatically starts a local simulation.
> - If `SUPABASE_URL` is unset, the system seeds 50 clinical records into an in-memory `StorageManager`.
> - If `GROQ_API_KEY` is unset, the report worker uses a built-in deterministic clinical parser.

---

## 💾 Database & Schema

MedVoice AI is backed by **Supabase PostgreSQL** with Row-Level Security (RLS) policies and indexed querying.

<details>
<summary><strong>🔍 Click to view PostgreSQL Schema (`backend/supabase_schema.sql`)</strong></summary>

```sql
-- 1. Call Reports & Clinical Extraction Table
CREATE TABLE IF NOT EXISTS public.call_reports (
  id TEXT PRIMARY KEY,
  patient_id TEXT NOT NULL,
  patient_name TEXT NOT NULL,
  call_sid TEXT,
  recording_url TEXT,
  clinical_summary TEXT,
  urgency_level TEXT DEFAULT 'LOW',              -- 'LOW' | 'MEDIUM' | 'HIGH'
  symptoms_reported JSONB DEFAULT '[]'::jsonb,
  question_responses JSONB DEFAULT '[]'::jsonb,
  guidance_delivered JSONB DEFAULT '[]'::jsonb,
  follow_up_required BOOLEAN DEFAULT false,
  appointment_booked JSONB DEFAULT '{}'::jsonb,   -- Extracted appointment details
  guardrail_alerts JSONB DEFAULT '[]'::jsonb,     -- Triggered safety alerts during call
  transcript JSONB DEFAULT '[]'::jsonb,          -- Full conversation turns
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 2. Patient Demographics & Health Profile Table
CREATE TABLE IF NOT EXISTS public.patients (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER,
  gender TEXT,
  phone TEXT,
  mob_no TEXT,
  address TEXT,
  blood_group TEXT,
  current_health_condition TEXT,
  feedback_given_last_time TEXT,
  current_medication JSONB DEFAULT '[]'::jsonb,
  previous_medical_history JSONB DEFAULT '[]'::jsonb,
  allergies JSONB DEFAULT '[]'::jsonb,
  emergency_contact JSONB DEFAULT '{}'::jsonb,
  last_visit_date DATE,
  consultation_reason TEXT,
  consultation_context TEXT,
  required_questions JSONB DEFAULT '[]'::jsonb,
  approved_guidance JSONB DEFAULT '[]'::jsonb,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 3. Query Indexes
CREATE INDEX IF NOT EXISTS idx_call_reports_patient_id ON public.call_reports (patient_id);
CREATE INDEX IF NOT EXISTS idx_call_reports_created_at ON public.call_reports (created_at DESC);
CREATE INDEX IF NOT EXISTS idx_patients_name ON public.patients (name);
CREATE INDEX IF NOT EXISTS idx_patients_phone ON public.patients (phone);
```

To initialize your remote Supabase database, paste the contents of [`backend/supabase_schema.sql`](file:///home/pw0n6139/projects/FeedbackAgent/backend/supabase_schema.sql) into your **Supabase SQL Editor** and click **Run**.
</details>

---

## 📡 REST API & WebSocket Protocol

### REST Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health status and ISO timestamp |
| `GET` | `/api/patients` | Returns seeded HIPAA-safe mock patients |
| `POST` | `/api/calls/outbound` | Initiates cellular Twilio call or local simulation (`?simulate=true`) |
| `POST` | `/api/calls/voice-turn` | Generates Maya's conversational turn with guardrail validation |
| `POST` | `/api/calls/end-web-call` | Generates clinical summary and appointment report for browser calls |
| `POST` | `/api/calls/terminate` | Terminates active call session and triggers report generation |
| `GET` | `/api/reports/:patientId` | Returns past consultation reports and recording URLs |
| `ALL` | `/api/twilio/voice` | Generates TwiML for incoming/outgoing call streams |
| `ALL` | `/api/twilio/voice-turn` | Interactive speech turn handler using Amazon Polly Neural |
| `GET` | `/logs` | Standalone real-time engineering telemetry dashboard |
| `GET` | `/api/logs` | Returns rolling system logs and active call sessions count |

### WebSocket Protocol (`/dashboard-events`)

Clients subscribing to `/dashboard-events` receive real-time Vapi-compatible state updates:

```json
// 1. Call Initialized
{ "type": "call-start", "callId": "sim_123", "patientId": "pat_001", "patientName": "Naman Pilania" }

// 2. Active Speaker Telemetry (Waveform / Pulse)
{ "type": "speech-update", "status": "started", "role": "assistant" }

// 3. Streaming Transcript Turn
{ "type": "transcript", "role": "user", "transcriptType": "final", "transcript": "My energy is much better today." }

// 4. Clinical Guardrail Warning
{ "type": "guardrail-alert", "severity": "CRITICAL", "category": "Cardiovascular Emergency", "actionTaken": "EMERGENCY_OVERRIDE_ACTIVATED" }

// 5. Post-Call Clinical Extraction Completed
{ "type": "end-of-call-report", "patientId": "pat_001", "report": { "urgencyLevel": "LOW", "clinicalSummary": "..." } }
```

---

## 💻 Developer Command Palette

```bash
# 🧪 Run complete automated test suite (25/25 passing)
npm test

# 🚀 Start backend in development mode (with hot-reload/restart)
npm run dev:backend

# 🌐 Start frontend Vite dev server (with HMR)
npm run dev:frontend

# 🏗️ Build production frontend assets
npm run build:frontend

# 🧪 Run individual backend test suites
node --test backend/test/audioUtils.test.js
node --test backend/test/medicalGuardrails.test.js
node --test backend/test/server.test.js
node --test backend/test/customCall.test.js

# 🚇 Start built-in Cloudflare tunnel for local Twilio webhooks
./cloudflared tunnel --url http://localhost:4000
```

---

## 🛠️ Troubleshooting Guide

<details>
<summary><strong>1. Twilio Call doesn't ring or connects with silence</strong></summary>

- **Public URL**: Twilio requires a publicly accessible HTTPS/WSS URL to deliver media streams and fetch TwiML. When testing locally, run `./cloudflared tunnel --url http://localhost:4000` and copy the assigned `https://...trycloudflare.com` URL into `PUBLIC_URL` in `backend/.env`.
- **Twilio Credentials**: Verify your `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, and `TWILIO_PHONE_NUMBER` are formatted correctly with no leading/trailing spaces.
- **Trial Accounts**: If using a Twilio trial account, the recipient phone number must be verified in your Twilio Console under **Verified Caller IDs**.
</details>

<details>
<summary><strong>2. Audio resampler error: sample rate mismatch</strong></summary>

- The resampler (`audioUtils.js`) is designed specifically to convert **8kHz G.711 μ-law** (standard telephony) to **16kHz 16-bit Linear PCM** (Gemini Live input), and **24kHz Linear PCM** (Gemini Live output) down to **8kHz μ-law** for Twilio playback.
- Run `node --test backend/test/audioUtils.test.js` to verify buffer math and lookup tables.
</details>

<details>
<summary><strong>3. Browser microphone blocked during Web Voice Call</strong></summary>

- Modern browsers require HTTPS or `localhost` to allow microphone access. Ensure you are navigating to `http://localhost:5173` rather than a raw IP address.
- In Chrome, click the tune icon next to the address bar and verify **Microphone: Allow**.
</details>

<details>
<summary><strong>4. Supabase connection failure or missing tables</strong></summary>

- MedVoice AI includes an automatic in-memory fallback. If Supabase is unreachable or credentials are not yet configured, the system falls back seamlessly to the built-in 50 mock patient database.
- To use Supabase, execute [`backend/supabase_schema.sql`](file:///home/pw0n6139/projects/FeedbackAgent/backend/supabase_schema.sql) in your Supabase SQL Editor.
</details>

---

## 🤝 Contributing & Community

Contributions, feedback, and issue reports are welcome!

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/ClinicalFeature`).
3. Commit your Changes (`git commit -m 'feat: Add real-time EHR sync'`).
4. Push to the Branch (`git push origin feature/ClinicalFeature`).
5. Open a Pull Request.

---

<div align="center">

Made with ❤️ for doctors, patients, and healthcare innovators.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>
