# The Nest: Development Sprint - Implementation Guide

This document outlines the specific implementation requirements for the upcoming development sprint, focusing on the Trainer Overview, Athlete Management, and SOAP Notes modules.

---

## 1. Trainer Overview Page
The dashboard acts as the central hub for the trainer. We are moving from static placeholders to dynamic widgets.

### Pending Actions Widget
* **Data Population:** The widget must fetch and display active "to-do" items from the backend.
* **Action Types:**
    * **Incomplete SOAP Notes:** Drafts that have not been finalized (e.g., "Drafted 2h ago").
    * **Rehab Reviews:** Athletes ready for progression based on completed sessions.
    * **Clearance Tasks:** Approving morning availability or return-to-play status.
* **UI Requirement:** Each item should include a priority level (e.g., "Urgent") and a direct link to the relevant action page.

### Weekly Planner Widget
* **Appointment Logic:** Integrate the scheduler to populate the 7-day calendar grid.
* **Entries:** Create interactive slots for individual athlete treatments and team-wide clinic hours.
* **Functionality:** Clicking an appointment should show a quick-view modal of the athlete's current injury status.

---

## 2. Athletes Page
Refining the athlete management system to improve data granularity and simplify the interface.

### Profile & Injury Management
* **Editable Profiles:** Implement an "Edit" mode for athlete profiles to update personal details and medical history.
* **Injury Assignment:**
    * Add functionality to assign specific **Injury Types** (e.g., Sprain, Tendinopathy).
    * Link injuries to a **Body Part** (e.g., Ankle, Knee) to support the "Injury Hotspots" analytics.
* **Status Tracking:** Ensure the "Limited" or "Out" status is tied directly to the active injury record.

### Schema Simplification
* **Consolidation:** Merge "Sport" and "Team" into a single **Team** field.
* **Format:** Use descriptive team names (e.g., "Men's Varsity Soccer") to reduce redundant data entry and clutter in the UI.

---

## 3. SOAP Notes Page
Enhancing the documentation workflow to be more intuitive and efficient.

### Hierarchical Selection
* **Two-Tier Dropdown:**
    1. **Primary Dropdown:** Select the **Team**.
    2. **Secondary Dropdown:** Select the **Athlete** (dynamically filtered to only show members of the selected team).
* **Rationale:** Reduces the time spent scrolling through a master list of all athletes.

### Editing Capabilities
* **Note Updates:** Allow trainers to edit existing SOAP notes.
* **Version Control:** Maintain a "Last Updated" timestamp for each note to ensure accurate record-keeping for medical compliance.