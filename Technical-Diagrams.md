# Technical Diagrams

Engineering diagrams that map the system at increasing levels of detail. For customer-facing interaction diagrams, see **[User Flow & Swimlane](User-Flow-Swimlane)**.

---

## Diagram 1 — High-Level Architecture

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

## Diagram 2 — Detailed Technical Architecture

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

## Diagram 3 — Data Flow Diagram (Level 1)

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

## Diagram 4 — Entity Relationship Diagram (ERD)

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

## Diagram 5 — Sequence Diagram: User Login Flow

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

## Diagram 6 — Sequence Diagram: SOAP Note Creation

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
