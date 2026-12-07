<div align="center">

# 🛒 DukaanAI — Speak. Manage. Grow.

**A voice-first, multilingual business management platform built for India's kirana stores, fruit & vegetable vendors, and neighbourhood retailers.**

*Speak naturally in **Tamil, Tanglish, Hindi, Hinglish, or English** — DukaanAI turns everyday shop talk into accurate bills, udhar (credit) tracking, inventory updates, and instant business answers.*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Railway-16834A?style=for-the-badge&logo=railway&logoColor=white)](https://dukaanai-production.up.railway.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E42?style=for-the-badge)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-24%20(node%3Asqlite)-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](backend/package.json)
[![React + TypeScript](https://img.shields.io/badge/React%2018-TypeScript%20%2B%20Vite-125C39?style=for-the-badge&logo=react&logoColor=white)](frontend/package.json)
[![Multilingual Voice](https://img.shields.io/badge/Voice-Web%20Speech%20%2B%20Offline%20Whisper-202A24?style=for-the-badge)](#architecture)

[🚀 Try Live App](https://dukaanai-production.up.railway.app) •
[✨ Key Features](#key-features) •
[📸 Screenshots](#screenshots) •
[🗣️ Voice Commands](#voice-commands) •
[⚙️ Quick Start](#quick-start) •
[📚 Docs](#docs)

> **Team Operation Mole** • Built for **Scaler × Wispr — Build for Bharat 2026**

</div>

---

## 💡 Why DukaanAI?

Most retail POS apps expect shopkeepers to stop serving customers, navigate nested English menus, type product SKUs, and tap small dropdowns. During peak shop hours, that friction sends owners straight back to paper notebooks.

**DukaanAI flips the workflow:** just press the mic and speak the way you talk at the counter — even code-mixed across languages, regional numbers, and grams/kilograms — and review a single clear confirmation card before anything touches your ledger.

| Everyday Counter Reality | How DukaanAI Handles It |
|---|---|
| *"Ramesh ku 2 kg arisi, 1 oil packet, 300 rupees, 100 mattum kuduthaar."* | Detects Tanglish, parses items & quantities, records **₹300 total / ₹100 paid / ₹200 Udhar**, updates stock & customer ledger atomically. |
| Customer gives ₹500 cash for a ₹260 fruit order | Calculates **₹240 change to return** clearly on the confirmation card so you never miscalculate. |
| Browser speech recognition fails or goes offline | Automatically falls back to the **built-in local Whisper (`Xenova/whisper-base`)** PCM WAV transcriber on the backend. |
| Switching from groceries to produce | Choose **Vegetables & Fruits** (or **Street Vendor / Cart**, **Hardware / Electrical**) to swap in ready-made regional aliases and price-by-weight tools. |

---

<a id="key-features"></a>
## ✨ Key Features

- 🎙️ **Dual-Mode Multilingual Voice Stage**
  - Supports **Tamil (`தமிழ்`), Tanglish, Hindi (`हिन्दी`), Hinglish, and English** with automatic language detection and spoken TTS replies.
  - Combines live browser `Web Speech API` capture with an offline quantized **Whisper (`Xenova/whisper-base`, `q8`)** server endpoint (`/api/voice/transcribe`), plus quick sample chips and a text bar fallback.
  - Understands regional number & fraction words (`irunooru`, `rendu nooru`, `do sau`, `arai`, `kaal`, `அரை`), honorifics, gram-to-kg (`500g` → `0.5 kg`), and ml-to-litre conversions.

- 🛡️ **Trust Engine & Integer-Paise Accounting**
  - Every financial calculation runs deterministically in **integer paise** (`1 INR = 100 paise`) inside SQLite ACID transactions (`node:sqlite`).
  - Never silently creates unknown customers (*"New customer, Arjun. Add?"*), never assumes an unstated payment is paid, flags insufficient stock & high amounts, blocks duplicate submissions via `idempotencyKey`, and supports full atomic **Undo** (*"Delete last entry"*).

- ⚖️ **Price-by-Weight Upload, Quantity Steppers & Custom Aliases**
  - Edit item quantities on the confirmation card with `-` / `+` controls and instant **`250g` • `500g` • `1 kg` • `2 kg`** shortcuts.
  - Manage prices per weight/unit inline, batch-edit in the **Bulk Price-by-Weight** table, or import/export CSV sheets (`POST /api/inventory/bulk`).
  - Teach DukaanAI local shop lingo (e.g., mapping `"samba"` → `Rice`) anytime from the Inventory screen.

- 🏪 **4 Business-Type Starter Catalogs**
  - Switchable catalogs tailored for **Kirana & General Store**, **Vegetables & Fruits**, **Street Vendor / Cart**, and **Hardware / Electrical**, each preloaded with multilingual Tamil/Hindi/Tanglish/Hinglish/English aliases.

- 📊 **Complete Shop Operations Workspace**
  - **Home Dashboard**, **Sales Ledger**, **Inventory & Aliases**, **Customers & Ledgers**, **Udhar / Credit Tracker**, **Expenses**, **Suppliers & Restock Purchases**, **Reports & Smart Reordering Estimates**, and **Settings**.

---

<a id="screenshots"></a>
## 📸 Screenshots

<div align="center">

| Onboarding (Mobile) | Voice-First Home (Mobile) | Desktop Workspace |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-onboarding-mobile.png" alt="DukaanAI Onboarding Mobile" width="260" /> | <img src="docs/screenshots/02-dashboard-mobile.png" alt="DukaanAI Voice Dashboard Mobile" width="260" /> | <img src="docs/screenshots/03-dashboard-desktop.png" alt="DukaanAI Desktop Workspace" width="420" /> |

</div>

---

<a id="architecture"></a>
## ⚙️ Architecture & 8-Step Voice Pipeline

```mermaid
flowchart LR
    A["Speak: Web Speech or Local Mic"] --> B["Transcribe: Browser STT or Whisper q8"]
    B --> C["Detect Language: TA / Tanglish / HI / Hinglish / EN"]
    C --> D["Hybrid NLU: Gemini 3.8 Flash + Fallback"]
    D --> E["Trust Engine: Paise Math and Guards"]
    E --> F{"Needs Confirm?"}
    F -- "Mutation" --> G["Confirmation Card: Qty Steppers & Yes/No"]
    F -- "Read Query" --> I["Spoken Answer: TTS in Shop Language"]
    G -- "Confirmed" --> H["SQLite ACID Commit and Undo Log"]
    H --> I
```

---

<a id="voice-commands"></a>
## 🗣️ Try These Voice Commands

| Language / Style | Spoken Command | What DukaanAI Does |
|---|---|---|
| **Tanglish (Credit Sale)** | `"Ramesh ku 2 kg arisi, 1 oil packet, 300 rupees, 100 mattum kuduthaar."` | Creates confirmation for **₹300** total, **₹100** paid, **₹200** pending Udhar; deducts Rice (`2 kg`) & Oil (`1 packet`). |
| **Tanglish (Payment)** | `"Ramesh innaiku 100 rupees kuduthaar."` | Shows existing balance, confirms **₹100** receipt, and updates Ramesh's Udhar. |
| **Tanglish (Credit Query)** | `"Yaaru innum kadan kudukkala?"` | Queries live SQLite ledgers, sorts highest debtors first, and reads the top balances aloud. |
| **Tamil Script (Sale)** | `"ரமேஷ் 2 கிலோ அரிசி, 1 எண்ணெய்"` | Matches Tamil product aliases (`அரிசி`, `எண்ணெய்`) and opens confirmation card. |
| **Hindi Script (Payment)** | `"रमेश से 100 रुपये मिले।"` | Logs customer payment receipt with Hindi spoken response. |
| **Hinglish (Regional Number)** | `"Ramesh ne do sau rupaye diye"` | Parses `"do sau"` → **₹200** and applies payment to Ramesh's account. |
| **Tanglish (Analytics)** | `"Innikki sales evlo?"` → `"Yesterday vida adhigama?"` | Answers multi-turn questions grounded strictly in live SQLite records. |
| **English / Voice Undo** | `"Delete last entry"` | Atomically reverses the latest reversible sale, payment, expense, or purchase. |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, TypeScript 5.7, Vite 6, Lucide Icons, Warm Ivory Light Design Tokens |
| **Backend** | Node.js 24 (`node:sqlite`), Express 4.21, Integer-Paise ACID Accounting |
| **Voice & Speech** | Browser Web Speech API (`SpeechRecognition` & `speechSynthesis`) + Local Whisper (`@huggingface/transformers`, `Xenova/whisper-base` q8 WAV decoder) |
| **Intent Extraction (NLU)** | Hybrid: Optional `@google/genai` (`gemini-3.8-flash`) + Zero-key Deterministic Multilingual NLU Engine |
| **Database** | SQLite (`database/schema.sql`, `node:sqlite`) + PostgreSQL migration DDL (`database/postgres_migration.sql`) |
| **Deployment & Testing** | Docker (`Dockerfile`), Railway (`railway.toml`), Render (`render.yaml`), In-process Node Test Runner (`tests/run-tests.mjs`) |

---

<a id="quick-start"></a>
## ⚡ Quick Start

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/kavyashree-27122007/DukaanAI.git
cd DukaanAI
npm run install:all
```

### 2. Configure Environment *(Optional)*
```bash
cp .env.example .env
```
> DukaanAI works **out of the box with zero external API keys** using built-in SQLite (`node:sqlite`), deterministic multilingual NLU, and offline Whisper transcription. Optionally set `GEMINI_API_KEY` in `.env` to enable `@google/genai` (`gemini-3.8-flash`) structured extraction.

### 3. Seed Demonstration Database
Preloads sample customers, regional product aliases, suppliers, and historical sales/expenses:
```bash
npm run db:seed
```

### 4. Run Locally
```bash
# Development mode (Express backend :4000 + Vite HMR :5173)
npm run dev

# Or single-port production mode (Express serves built frontend/dist)
npm run build
npm start
```

### 5. Run Automated Tests
```bash
npm test
```

### 6. Run with Docker
```bash
docker build -t dukaanai .
docker run -p 4000:4000 dukaanai
```

---

## 📁 Project Structure

```text
DukaanAI/
├── backend/                  # Express API, Language Detector, Hybrid NLU, Whisper STT, Trust Engine
│   └── src/
│       ├── db/               # SQLite wrapper, seed data, 4 business-type preset catalogs
│       ├── routes/           # REST endpoints (/api/voice/*, /api/inventory/*, /api/reports, etc.)
│       └── services/         # Business logic, Validation/Trust Engine, NLU & STT services
├── frontend/                 # React + TypeScript + Vite Warm Ivory UI
│   └── src/
│       ├── components/       # VoiceStage, ConfirmationCard, OnboardingFlow, LayoutShell
│       ├── pages/            # Home, Sales, Inventory (Bulk Price/CSV), Credit, Expenses, Suppliers, Reports
│       └── services/         # API client, Web Speech & Local Mic WAV recorder, TTS provider
├── database/                 # schema.sql, postgres_migration.sql, seed.js
├── tests/                    # Automated backend, multilingual NLU, Trust Engine & E2E tests
├── docs/                     # Pitch deck (HTML/PDF), Demo script, Pilot plan, Jury audit, Screenshots
├── Dockerfile                # Multi-stage production container (Frontend build + Node 24 runtime)
├── railway.toml              # Railway deployment config
└── render.yaml               # Render blueprint config
```

---

<a id="docs"></a>
## 📚 Documentation & Deliverables

- [Architecture & Data Models](ARCHITECTURE.md)
- [REST API Reference](API.md)
- [Environment Setup Guide](ENV_SETUP.md)
- [Testing & Verification Report](TESTING.md)
- [Known Limitations](LIMITATIONS.md)
- [3-Minute Live Demo Script](docs/DEMO_SCRIPT.md)
- [Pitch Deck (PDF)](docs/DukaanAI_Pitch_Deck.pdf) & [Interactive HTML Deck](docs/PITCH_DECK.html)
- [Impact & 100-Shop Pilot Plan](docs/IMPACT_AND_PILOT.md)
- [Critical Jury Self-Audit](docs/JURY_EVALUATION.md)

---

## 📜 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

---

<div align="center">

Built with 💗 and 🎵 by **Kavyashree**

If you like this project, please give it a ⭐ on GitHub!

</div>
