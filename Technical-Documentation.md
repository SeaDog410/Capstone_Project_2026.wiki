# Technical Documentation

A single reference for setup instructions, architecture decisions, and all system diagrams.

---

## 1. Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later

### Setup

1. Clone or download the repository.
2. Open a terminal in the project root and install dependencies:

```bash
npm install
```

### Starting the Server

**Production mode:**
```bash
npm start
```

**Development mode** (auto-restarts on file changes):
```bash
npm run dev
```

The app will be available at [http://localhost:3000](http://localhost:3000).

### First Use

On first run the SQLite database is created automatically — no manual setup required. Open the app in your browser and register an account to get started.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT`   | `3000`  | Port the server listens on |

To use a different port:
```bash
PORT=8080 npm start
```

### Default Credentials

No seed credentials are required. Register the first account through the UI — the first registered user is assigned the **Trainer** role by default.

### Project Structure

| Path | Description |
|------|-------------|
| `server.js` | Express entry point |
| `db/schema.js` | SQLite database initialization |
| `routes/` | API route handlers (auth, athletes, encounters, rehab, inventory, voice) |
| `middleware/auth.js` | JWT authentication middleware |
| `public/index.html` | Frontend SPA entry point |

---

## 2. Tech Stack & Why

| Technology | Role | Rationale |
|---|---|---|
| **Node.js** | Runtime | JavaScript on both client and server eliminates context-switching; large ecosystem with strong async I/O for handling concurrent trainer sessions. |
| **Express.js** | Web framework | Minimal, unopinionated framework that maps cleanly to REST conventions; every route file is a standalone module, making the codebase easy to navigate. |
| **SQLite** | Database | Zero-config, file-based, self-contained — no separate DB server to install or maintain. Ideal for single-machine desktop deployment where the database is one file (`nest.db`) alongside the source code. |
| **Vanilla JS (SPA)** | Frontend | No build toolchain, no bundler, no framework churn. The entire UI ships as static files served by Express. CDN-loaded Tailwind CSS and Material Symbols provide styling and icons without a local build step. |
| **JWT (jsonwebtoken)** | Authentication | Stateless tokens mean the server holds no session state. Every request is self-contained and verifiable with a single `jwt.verify` call — straightforward to implement and easy to audit. |
| **bcryptjs** | Password hashing | Industry-standard adaptive hashing (cost factor configurable) with no native dependencies — pure JS, so it installs reliably across platforms without compiler requirements. |
| **OpenAI Whisper API** | Voice transcription | Whisper delivers high-accuracy transcription of athletic trainer dictation, enabling voice-to-SOAP workflows without maintaining a local speech model. |

---

## 3. Customer-Facing Diagrams

These diagrams illustrate how users navigate and interact with the system.

### User Flow — Trainer Journey

Maps the primary trainer workflow from login through the four main feature areas. Decision points show where the path branches based on system state or user choice.

```mermaid
flowchart TD
    Start([Start])
    Login["Login Page\nEnter credentials"]
    AuthCheck{Auth OK?}
    LoginErr["Show error message"]
    Dashboard["Dashboard"]

    Actions["View Pending Actions"]
    ResolveTask["Resolve clearance task\nMark complete / update status"]
    Done1([Done])

    Roster["View Athlete Roster"]
    OpenProfile["Open athlete profile"]
    CreateSOAP["Create SOAP Note"]
    VoiceCheck{Voice available?}
    VoiceRecord["Record audio"]
    Transcribe["Whisper transcription"]
    ReviewTranscript["Review transcript"]
    ManualEntry["Type manually"]
    SaveSOAP["Save SOAP Note"]
    Done2([Done])

    Rehab["View / Edit Rehab Program"]
    MarkExercise["Mark exercise complete"]
    Done3([Done])

    Inventory["Inventory"]
    AddRemove["Add / Remove item"]
    StockCheck{Below threshold?}
    LowAlert["Low stock alert displayed"]
    Done4([Done])

    Start --> Login
    Login --> AuthCheck
    AuthCheck -- "Invalid" --> LoginErr
    LoginErr --> Login
    AuthCheck -- "Valid" --> Dashboard

    Dashboard --> Actions
    Dashboard --> Roster
    Dashboard --> Rehab
    Dashboard --> Inventory

    Actions --> ResolveTask --> Done1

    Roster --> OpenProfile --> CreateSOAP
    CreateSOAP --> VoiceCheck
    VoiceCheck -- "Yes" --> VoiceRecord
    VoiceRecord --> Transcribe --> ReviewTranscript --> SaveSOAP
    VoiceCheck -- "No" --> ManualEntry --> SaveSOAP
    SaveSOAP --> Done2

    Rehab --> MarkExercise --> Done3

    Inventory --> AddRemove --> StockCheck
    StockCheck -- "Yes" --> LowAlert --> Done4
    StockCheck -- "No" --> Done4
```

---

### Swimlane Diagram — Multi-Role Interactions

Shows how Trainer, System, Athlete, and Coach interact in three key workflows.

```mermaid
sequenceDiagram
    participant T as Trainer
    participant S as System (The Nest)
    participant A as Athlete
    participant C as Coach

    rect rgb(230, 240, 255)
        Note over T,C: Flow 1 — SOAP Note Creation & Rehab Plan Delivery
        T->>S: Submit SOAP note (S, O, A, P fields)
        S->>S: Store encounter record in DB
        S-->>A: Rehab plan / HEP becomes available
        A->>S: View assigned HEP exercises
        S-->>A: Return exercise list with instructions
    end

    rect rgb(230, 255, 235)
        Note over T,C: Flow 2 — Clearance Status Update
        T->>S: Update athlete clearance status (Red / Yellow / Green)
        S->>S: Update athlete record in DB
        S-->>C: Roster status refreshed
        C->>S: View clearance dashboard
        S-->>C: Return privacy-safe status view
    end

    rect rgb(255, 245, 220)
        Note over T,C: Flow 3 — HEP Exercise Completion
        A->>S: Mark HEP exercise complete
        S->>S: Record rehab_completion entry
        S-->>T: Progress reflected on dashboard
        T->>S: View athlete rehab progress
        S-->>T: Return completion stats
    end
```

---

## 4. Engineering-Facing Diagrams

### High-Level Architecture

Shows the major system components and how they communicate.

```mermaid
graph TD
    Browser["Browser Client\nVanilla JS SPA"]
    Express["Express.js Server\nNode.js · Port 3000"]
    SQLite["SQLite Database\nnest.db"]
    OpenAI["OpenAI API\nWhisper · Voice Transcription"]

    Browser -->|"HTTP + Bearer JWT"| Express
    Express -->|"JSON response"| Browser
    Express -->|"SQL queries"| SQLite
    SQLite -->|"result sets"| Express
    Express -->|"audio file multipart"| OpenAI
    OpenAI -->|"transcript text"| Express
```

---

### Detailed Technical Architecture

Shows every route module, the middleware layer, which database tables each route touches, and static file serving.

```mermaid
graph LR
    subgraph Client["Browser Client"]
        SPA["app.js\nDashboard · Athletes\nSOAP Notes · Rehab\nInventory · Roster"]
        LS["localStorage\nnest_token JWT"]
    end

    subgraph Server["Express.js  server.js"]
        STATIC["express.static\npublic/"]
        MW["requireAuth Middleware\njwt.verify · requireRole"]

        subgraph Routes["Route Modules"]
            AUTH["/auth\nregister · login"]
            ATH["/api/athletes"]
            ENC["/api/encounters"]
            REH["/api/rehab"]
            INV["/api/inventory"]
            DASH["/api/dashboard"]
            CT["/api/clearance-tasks"]
            VOI["/voice\ntranscribe"]
        end
    end

    subgraph DB["SQLite  nest.db"]
        TU[("users")]
        TA[("athletes")]
        TE[("encounters")]
        TRP[("rehab_programs\nrehab_exercises\nrehab_completions\nexercise_library")]
        TI[("inventory\ninventory_loans")]
        TCT[("clearance_tasks")]
    end

    OpenAI["OpenAI\nWhisper API"]

    SPA -->|"no auth required"| AUTH
    SPA -->|"Bearer token"| MW
    SPA --> STATIC
    LS -.- SPA

    MW --> ATH
    MW --> ENC
    MW --> REH
    MW --> INV
    MW --> DASH
    MW --> CT
    MW --> VOI

    AUTH --- TU
    ATH --- TA
    ATH --- TU
    ENC --- TE
    ENC --- TA
    REH --- TRP
    REH --- TA
    INV --- TI
    DASH --- TA
    DASH --- TE
    DASH --- TRP
    DASH --- TI
    CT --- TCT
    CT --- TA
    VOI -->|"audio"| OpenAI
    OpenAI -->|"transcript"| VOI
```

---

### Data Flow Diagram (Level 1)

Shows external entities, system processes, data stores, and the data flows between them.

```mermaid
graph TD
    %% ── External entities ──────────────────────────────────────────
    Trainer["Trainer / Admin"]
    Athlete["Athlete"]
    OAI["OpenAI Whisper API"]

    %% ── Processes ──────────────────────────────────────────────────
    P1(["P1\nAuthentication"])
    P2(["P2\nSOAP Note Creation"])
    P3(["P3\nRehab Tracking"])
    P4(["P4\nInventory Management"])
    P5(["P5\nDashboard Aggregation"])
    P6(["P6\nVoice Transcription"])
    P7(["P7\nAthlete Management"])
    P8(["P8\nClearance Tasks"])

    %% ── Data stores ────────────────────────────────────────────────
    DS1[("DS1: users")]
    DS2[("DS2: athletes")]
    DS3[("DS3: encounters")]
    DS4[("DS4: rehab_programs\nrehab_exercises\nrehab_completions")]
    DS5[("DS5: inventory\ninventory_loans")]
    DS6[("DS6: clearance_tasks")]

    %% ── Authentication ─────────────────────────────────────────────
    Trainer -->|"credentials"| P1
    Athlete -->|"credentials"| P1
    P1 <-->|"user record"| DS1
    P1 -->|"JWT token"| Trainer
    P1 -->|"JWT token"| Athlete

    %% ── SOAP Notes ─────────────────────────────────────────────────
    Trainer -->|"SOAP data"| P2
    P2 <-->|"read / write"| DS3
    P2 <-->|"athlete lookup"| DS2
    P2 -->|"saved note"| Trainer

    %% ── Voice → SOAP ───────────────────────────────────────────────
    Trainer -->|"audio recording"| P6
    P6 -->|"audio file"| OAI
    OAI -->|"transcript text"| P6
    P6 -->|"transcript"| Trainer

    %% ── Rehab ──────────────────────────────────────────────────────
    Trainer -->|"program + exercises"| P3
    Athlete -->|"completion data"| P3
    P3 <-->|"read / write"| DS4
    P3 -->|"HEP + progress"| Athlete

    %% ── Inventory ──────────────────────────────────────────────────
    Trainer -->|"item data / checkout / check-in"| P4
    P4 <-->|"read / write"| DS5
    P4 -->|"inventory status"| Trainer

    %% ── Dashboard ──────────────────────────────────────────────────
    Trainer -->|"summary request"| P5
    P5 -->|"queries"| DS2
    P5 -->|"queries"| DS3
    P5 -->|"queries"| DS4
    P5 -->|"queries"| DS5
    P5 -->|"stats + charts"| Trainer

    %% ── Athlete Management ─────────────────────────────────────────
    Trainer -->|"athlete data"| P7
    P7 <-->|"read / write"| DS2
    P7 -->|"athlete profile"| Trainer

    %% ── Clearance Tasks ────────────────────────────────────────────
    Trainer -->|"task data"| P8
    P8 <-->|"read / write"| DS6
    P8 <-->|"athlete lookup"| DS2
    P8 -->|"task status"| Trainer
```

---

### Entity Relationship Diagram (ERD)

All 10 tables from `db/schema.js` with primary keys, foreign keys, and cardinality.

```mermaid
erDiagram
    users {
        INTEGER id PK
        TEXT email
        TEXT password_hash
        TEXT role
        TEXT name
        TEXT updated_at
        TEXT sync_status
    }

    athletes {
        INTEGER id PK
        INTEGER user_id FK
        TEXT name
        TEXT team
        TEXT clearance_status
        INTEGER trainer_id FK
        INTEGER age
        TEXT height
        INTEGER weight
        TEXT year
        TEXT phone
        TEXT emergency_contact_name
        TEXT emergency_contact_phone
        TEXT insurance
        TEXT blood_type
        TEXT allergies
        TEXT medications
        TEXT medical_history
        TEXT last_physical
        TEXT primary_physician
        TEXT injury_type
        TEXT body_part
        TEXT updated_at
        TEXT sync_status
    }

    clearance_tasks {
        INTEGER id PK
        INTEGER trainer_id FK
        INTEGER athlete_id FK
        TEXT note
        TEXT status
        TEXT created_at
        TEXT updated_at
    }

    encounters {
        INTEGER id PK
        INTEGER athlete_id FK
        INTEGER trainer_id FK
        TEXT subjective
        TEXT objective
        TEXT assessment
        TEXT plan
        TEXT voice_transcript
        TEXT injury_type
        TEXT body_part
        TEXT created_at
        TEXT updated_at
        TEXT sync_status
    }

    rehab_programs {
        INTEGER id PK
        INTEGER athlete_id FK
        INTEGER trainer_id FK
        TEXT name
        TEXT created_at
        TEXT updated_at
        TEXT sync_status
    }

    rehab_exercises {
        INTEGER id PK
        INTEGER program_id FK
        TEXT exercise_name
        INTEGER sets
        INTEGER reps
        TEXT frequency
        INTEGER sort_order
        TEXT updated_at
        TEXT sync_status
    }

    rehab_completions {
        INTEGER id PK
        INTEGER exercise_id FK
        INTEGER athlete_id FK
        TEXT completed_date
        TEXT updated_at
        TEXT sync_status
    }

    inventory {
        INTEGER id PK
        TEXT name
        TEXT category
        INTEGER quantity
        TEXT updated_at
        TEXT sync_status
    }

    inventory_loans {
        INTEGER id PK
        INTEGER inventory_id FK
        INTEGER athlete_id FK
        TEXT checked_out_at
        TEXT checked_in_at
        TEXT updated_at
        TEXT sync_status
    }

    exercise_library {
        INTEGER id PK
        TEXT name
        TEXT category
    }

    users ||--o{ athletes : "trainer_id"
    users |o--o| athletes : "user_id"
    users ||--o{ clearance_tasks : "trainer_id"
    users ||--o{ encounters : "trainer_id"
    users ||--o{ rehab_programs : "trainer_id"
    athletes ||--o{ clearance_tasks : "athlete_id"
    athletes ||--o{ encounters : "athlete_id"
    athletes ||--o{ rehab_programs : "athlete_id"
    athletes ||--o{ rehab_completions : "athlete_id"
    athletes ||--o{ inventory_loans : "athlete_id"
    rehab_programs ||--|{ rehab_exercises : "program_id"
    rehab_exercises ||--o{ rehab_completions : "exercise_id"
    inventory ||--o{ inventory_loans : "inventory_id"
```

---

### Sequence Diagram — User Login Flow

Reflects the actual JWT flow in `routes/auth.js` and `middleware/auth.js`.

```mermaid
sequenceDiagram
    participant Browser
    participant Express as Express Server
    participant DB as SQLite
    participant bcrypt
    participant JWT as jsonwebtoken

    Browser->>Express: POST /auth/login { email, password }
    Express->>DB: SELECT id, email, password_hash, role, name WHERE email = ?
    DB-->>Express: user row (or null)

    alt user not found
        Express-->>Browser: 401 Invalid credentials
    else user found
        Express->>bcrypt: bcrypt.compare(password, password_hash)
        bcrypt-->>Express: true / false
        alt password mismatch
            Express-->>Browser: 401 Invalid credentials
        else password matches
            Express->>JWT: jwt.sign({ id, email, role, name }, JWT_SECRET, { expiresIn: "24h" })
            JWT-->>Express: signed token string
            Express-->>Browser: 200 { token, user: { id, email, role, name } }
            Browser->>Browser: localStorage.setItem("nest_token", token)
        end
    end

    Note over Browser,Express: Subsequent authenticated requests
    Browser->>Express: GET /api/athletes  Authorization: Bearer <token>
    Express->>JWT: jwt.verify(token, JWT_SECRET)
    JWT-->>Express: decoded { id, email, role, name }
    Express->>Express: req.user = decoded → next()
    Express-->>Browser: 200 protected resource
```

---

### Sequence Diagram — SOAP Note Creation

Includes the optional voice transcription path via `routes/voice.js` and `routes/encounters.js`.

```mermaid
sequenceDiagram
    participant Trainer as Trainer Browser
    participant Express as Express Server
    participant JWT as jwt.verify (requireAuth)
    participant Whisper as OpenAI Whisper API
    participant DB as SQLite

    Trainer->>Trainer: Opens encounter form, selects athlete

    opt Voice transcription path
        Trainer->>Express: POST /voice/transcribe  multipart audio file
        Express->>JWT: jwt.verify(token, JWT_SECRET)
        JWT-->>Express: decoded req.user
        Express->>Whisper: audio file (model: whisper-1)
        Whisper-->>Express: { text: "transcribed text..." }
        Express-->>Trainer: 200 { transcript: "transcribed text..." }
        Trainer->>Trainer: Auto-fills SOAP fields with transcript text
    end

    Trainer->>Trainer: Reviews and edits subjective, objective, assessment, plan
    Trainer->>Express: POST /api/encounters { athlete_id, injury_type, body_part, subjective, objective, assessment, plan, voice_transcript? }
    Express->>JWT: jwt.verify(token, JWT_SECRET)
    JWT-->>Express: decoded req.user (trainer_id)
    Express->>DB: INSERT INTO encounters (athlete_id, trainer_id, subjective, objective, assessment, plan, voice_transcript, injury_type, body_part)
    DB-->>Express: new encounter row
    Express-->>Trainer: 201 { id, athlete_id, trainer_id, created_at, ... }
    Trainer->>Trainer: Encounter list updated in UI
```

---

## 5. Implementation Details

### Database Design

The schema in `db/schema.js` is initialized automatically on first run using `CREATE TABLE IF NOT EXISTS` — no migrations tooling required.

**Key decisions:**
- **Normalized schema** — Athletes, encounters, rehab programs, and inventory are separate tables joined by foreign keys rather than denormalized blobs. This allows per-table queries for the dashboard aggregation endpoint without loading unneeded data.
- **Audit fields** — Every table carries `updated_at` (ISO timestamp) and `sync_status` (`pending` / `synced`) columns. These are reserved for a future offline-sync feature and cost essentially nothing to maintain.
- **Foreign key constraints** — SQLite foreign keys are enabled at connection time (`PRAGMA foreign_keys = ON`), preventing orphaned encounter or rehab records if an athlete is deleted.
- **Clearance tasks** — Stored as a dedicated `clearance_tasks` table (not a status field on `athletes`) so that multiple outstanding tasks per athlete can be tracked independently and individually resolved.

### Authentication

Auth is handled entirely in `routes/auth.js` and `middleware/auth.js`:

- **Stateless JWTs** — No sessions, no server-side token store. The signed token contains `{ id, email, role, name }` and is verified on every protected request via `jwt.verify`. The 24-hour expiry is enforced by the token itself.
- **bcrypt hashing** — Passwords are never stored in plaintext. `bcrypt.hash` with the default cost factor is applied at registration; `bcrypt.compare` is used at login. The pure-JS `bcryptjs` package is used to avoid native compilation dependencies.
- **Role enforcement** — The `requireRole(...roles)` middleware checks `req.user.role` after `requireAuth` decodes the token. Trainers have full access; Athletes are restricted to their own rehab and completion records; Coaches receive a read-only clearance view.

### Frontend

The frontend is a single-page application delivered as static files from `public/`:

- **No framework, no build step** — The entire UI is written in vanilla JS (`public/app.js`). Views are rendered by manipulating the DOM directly. This eliminates a build pipeline and keeps the deployment a simple `npm start`.
- **CDN-loaded dependencies** — Tailwind CSS and Material Symbols are loaded from CDN links in `index.html`. No `node_modules` are required on the client side.
- **Client-side routing** — Navigation between Dashboard, Athletes, SOAP Notes, Rehab, and Inventory views is handled by showing/hiding sections in the DOM, with the JWT stored in `localStorage` under the key `nest_token`.
- **Design system** — UI follows the spec in [DESIGN.md](DESIGN) — Power Red (`#CC0000`) primary, Lexend font, sharp (0 px) corners, bold borders, and Material Design 3 color tokens.
