# PRD: The Nest — Sprint 2 Functional Enhancements

## Problem Statement

Trainers using The Nest currently face several friction points in their daily workflow. The Trainer Overview dashboard shows static placeholder data instead of real actionable items, making it unreliable as a central hub. Athlete profiles contain minimal information — no medical history, no contact details, no physical attributes — forcing trainers to maintain that data outside the system. SOAP notes cannot be edited after creation, which is a problem when a trainer makes a mistake or needs to finalize a draft. The SOAP note creation form also shows a flat list of all athletes, which becomes slow to navigate as the roster grows. Together, these gaps mean trainers cannot rely on The Nest as their single source of truth.

## Solution

This sprint delivers four functional improvements to The Nest:

1. **Dynamic Trainer Dashboard** — The Pending Actions widget pulls real data from the backend, surfacing incomplete SOAP drafts, athletes ready for rehab progression review, and trainer-assigned clearance tasks. The Weekly Planner displays existing encounters and rehab sessions in a 7-day view with a click-to-view athlete modal.
2. **Rich Athlete Profiles** — Clicking an athlete's name opens a full profile modal with personal, physical, and medical information. All fields are editable inline.
3. **SOAP Note Editing** — Trainers can edit any field on an existing SOAP note, with a "Last Updated" timestamp maintained for compliance.
4. **Two-Tier SOAP Note Dropdown** — The athlete selector on the SOAP note form cascades Team → Athlete, reducing scroll time on large rosters.

## User Stories

1. As a trainer, I want to see a live list of incomplete SOAP note drafts in my Pending Actions widget, so that I never forget to finalize a patient visit.
2. As a trainer, I want each pending SOAP draft to show the athlete's name, injury, and how long ago it was drafted, so that I can prioritize which to finish first.
3. As a trainer, I want each pending action item to link directly to the relevant page, so that I can act on it in one click.
4. As a trainer, I want to see athletes who are ready for rehab progression review in my Pending Actions widget, so that I can keep their programs on schedule.
5. As a trainer, I want to create a clearance task reminder for a specific athlete, so that I have a persistent prompt to approve their return-to-play status.
6. As a trainer, I want my clearance tasks to appear in the Pending Actions widget alongside SOAP drafts and rehab reviews, so that I have one unified to-do list.
7. As a trainer, I want to mark a clearance task as done, so that I can keep the Pending Actions widget clean and accurate.
8. As a trainer, I want to see the current week's encounters and rehab sessions in the Weekly Planner, so that I have a visual overview of athlete activity.
9. As a trainer, I want to click an appointment in the Weekly Planner and see a quick-view modal of that athlete's latest injury status, so that I can review their situation without navigating away.
10. As a trainer, I want to click on an athlete's name and see their full profile in a modal, so that I can access all their information in one place.
11. As a trainer, I want an athlete's profile to include their age, height, weight, team, year, and phone number, so that I have complete personal details on file.
12. As a trainer, I want an athlete's profile to include insurance provider, emergency contact name, and emergency contact phone number, so that I can act quickly in an emergency.
13. As a trainer, I want an athlete's profile to include blood type, allergies, current medications, medical history, last physical date, and primary physician, so that I have a complete medical picture before treating them.
14. As a trainer, I want an athlete's profile to include their current injury type and affected body part, so that I can see their injury status at a glance from the profile.
15. As a trainer, I want to enter an "Edit" mode on an athlete's profile modal, so that I can update any of their details without navigating to a separate page.
16. As a trainer, I want to save changes to an athlete's profile and see them reflected immediately, so that I know the update was successful.
17. As a trainer, I want to edit any field on an existing SOAP note (subjective, objective, assessment, plan, injury type, body part), so that I can correct mistakes or finalize a draft.
18. As a trainer, I want to see a "Last Updated" timestamp on each SOAP note, so that I have an accurate record of when the note was last modified for compliance purposes.
19. As a trainer, I want the SOAP note creation form to show a Team dropdown first, so that I can narrow down the athlete list before selecting an individual.
20. As a trainer, I want the Athlete dropdown on the SOAP note form to automatically filter to only members of the selected team, so that I spend less time scrolling through a full roster.
21. As a trainer, I want the team field on an athlete's profile to use a descriptive name (e.g., "Men's Varsity Soccer"), so that there is no ambiguity about which program they belong to.
22. As a trainer, I want the sport and team fields to be unified into a single team field, so that I only have to enter that information once per athlete.

## Implementation Decisions

### Schema Changes

- **`athletes` table:** Drop the `sport` column via `ALTER TABLE athletes DROP COLUMN sport`. Add 17 new columns: `age` (integer), `height` (text), `weight` (integer), `year` (text), `phone` (text), `emergency_contact_name` (text), `emergency_contact_phone` (text), `insurance` (text), `blood_type` (text), `allergies` (text), `medications` (text), `medical_history` (text), `last_physical` (text), `primary_physician` (text), `injury_type` (text), `body_part` (text). All new columns are nullable.
- **`clearance_tasks` table (new):** `id` (PK), `trainer_id` (FK users), `athlete_id` (FK athletes), `note` (text), `status` (text: 'pending'|'done', default 'pending'), `created_at`, `updated_at`. Three tasks seeded for demo: "Approve return-to-play — Marcus T.", "Review rehab progression — Sarah J.", "Update clearance status — Team A".
- **Seed data:** Insert realistic historical encounter records dated across Jul–Dec 2025 and Jan–May 2026 to support the Injury Hotspots analytics on the dashboard.

### Athletes API

- New `PATCH /api/athletes/:id` endpoint accepting any subset of the new profile fields. Restricted to the athlete's assigned trainer. Returns the updated athlete record.
- Existing `PATCH /api/athletes/:id/clearance` remains unchanged.

### Encounters API

- New `PATCH /api/encounters/:id` endpoint accepting any subset of SOAP fields (subjective, objective, assessment, plan, injury_type, body_part). Trainer-only, must own the encounter. Updates `updated_at` timestamp on save.

### Clearance Tasks API

- `GET /api/clearance-tasks` — returns all clearance tasks for the authenticated trainer, joined with athlete name.
- `POST /api/clearance-tasks` — creates a new clearance task. Body: `{ athlete_id, note }`.
- `PATCH /api/clearance-tasks/:id` — updates status ('pending' → 'done'). Trainer must own the task.

### Dashboard API

- Extend `GET /api/dashboard/summary` to include a `clearance_tasks` array of pending tasks alongside existing `incomplete_soaps` and `active_rehab` arrays.

### Athlete Profile Modal (Frontend)

- Clicking an athlete's name anywhere in the app opens a full-screen modal displaying all profile fields grouped into sections: Personal, Physical, Medical, Injury.
- Modal has a "Edit" button that switches all fields to editable inputs in place.
- On save, calls `PATCH /api/athletes/:id` and refreshes the modal with updated data.

### SOAP Notes Frontend

- Replace the flat athlete dropdown on the create/edit SOAP note form with a two-tier cascade: Team dropdown first, then Athlete dropdown populated dynamically via `GET /api/athletes` filtered client-side by the selected team.
- Add an "Edit" button to the SOAP note detail view. Clicking it enables all SOAP fields for editing and shows a "Save" button that calls `PATCH /api/encounters/:id`.
- Display the `updated_at` timestamp on the SOAP note detail view labeled "Last Updated."

### Trainer Dashboard Frontend

- **Pending Actions widget:** Aggregates and renders all three action types from the extended dashboard summary endpoint. Each item shows priority label, description, and a direct navigation link. Clearance tasks show athlete name and note text.
- **Weekly Planner:** Remains display-only. Populated from existing encounters and rehab data. Clicking an entry opens a quick-view modal showing the athlete's latest SOAP note summary and clearance status.
- **Recent Injury Feed:** Queries the encounters endpoint and renders athlete name, injury type, body part, status badge, and timestamp. Includes "Weekly" and "All" filter tabs.

## Testing Decisions

A good test verifies external behavior — what the API returns or what state it changes — not how it does it internally. Tests should not assert on SQL queries, internal function calls, or module structure. They should assert on HTTP response codes, response body shape, and database state after mutation.

**Modules to test:**

- **Athletes API:** Test that `PATCH /api/athletes/:id` correctly updates profile fields, rejects requests from trainers who do not own the athlete, and returns the updated record. Test that unknown fields are ignored.
- **Encounters API:** Test that `PATCH /api/encounters/:id` updates SOAP fields and advances `updated_at`. Test that a trainer cannot edit another trainer's encounter. Test that partial updates (only some fields) do not overwrite unmentioned fields with null.
- **Clearance Tasks API:** Test `POST` creates a task owned by the authenticated trainer. Test `GET` returns only the requesting trainer's tasks. Test `PATCH` transitions status correctly and rejects unauthorized updates.
- **Dashboard API:** Test that `GET /api/dashboard/summary` returns all three pending action types (incomplete SOAPs, active rehab, clearance tasks) in the expected shape, and that counts reflect actual database state.

There is no existing test suite in the codebase, so tests will establish the pattern. Use a real in-memory SQLite database (not mocks) to avoid the risk of mock/prod divergence.

## Out of Scope

- **Full appointment booking system** — the Weekly Planner is display-only this sprint. A dedicated `appointments` table with booking UI is deferred to a future sprint.
- **Clearance request workflow for athletes/coaches** — athletes and coaches cannot initiate clearance requests. Only trainers can create clearance tasks.
- **Voice recording UI** — the `/voice/transcribe` backend endpoint exists but frontend recording UI is not part of this sprint.
- **Offline sync** — `sync_status` columns exist in the schema but offline functionality is not implemented.
- **Admin user management panel** — out of scope.
- **Edit history / full audit log** — only a `updated_at` timestamp is maintained on SOAP notes; no per-field change history.
- **Multiple concurrent injuries per athlete** — athlete profile holds one `injury_type` and `body_part` field; multi-injury tracking is not supported.

## Further Notes

- The `sport` column drop is a one-way migration. Any athlete records with `sport` filled in but `team` blank should have their `team` manually set before the migration runs in production.
- The seeded 2025/2026 historical encounter data is for demo purposes only and should be clearly marked as seed data in the codebase so it can be cleanly removed before a real deployment.
- The Injury Hotspots & Rates chart compares 2025 season vs 2026 season data using the seeded encounter records.
- Clearance task `status` transitions are one-directional in this sprint (pending → done). There is no "reopen" flow.
