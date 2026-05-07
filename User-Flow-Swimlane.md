# User Flow & Swimlane Diagrams

Two customer-facing diagrams that illustrate how the trainer navigates The Nest and how multiple roles interact with the system.

---

## Diagram 1 — User Flow (Trainer Journey)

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

## Diagram 2 — Swimlane Diagram (Multi-Role Interactions)

Shows how Trainer, System, Athlete, and Coach interact in three key workflows. Each participant is a lane; arrows show who initiates each action and where data flows.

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
