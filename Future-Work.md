# Future Work

## What We Built

The Nest is a browser-based athletic training management system that solves the fragmentation problem facing college and high school athletic trainers — replacing paper logs, scattered spreadsheets, and non-compliant tools with a single secure platform. The current MVP delivers role-based access control, SOAP note documentation with voice transcription, athlete roster and clearance management, personalized rehab/HEP programs, and inventory tracking with QR scanning. Every feature was validated through direct interviews with athletic trainers who confirmed the pain points the system addresses. The platform is ready for real-world trainer use at the single-institution level and establishes a strong technical foundation for the features described below.

---

## Near-Term Roadmap — V2 (Next 6 Months)

These features are technically feasible extensions of the current codebase and have been prioritized based on trainer feedback.

| Feature | Description |
| :--- | :--- |
| **Coach Interface** | Role-specific view showing only Red / Yellow / Green clearance statuses for each athlete — no access to medical records, ensuring HIPAA compliance for coaching staff. |
| **Athlete Interface** | Gamified HEP checklist with progress visualization (completion streaks, exercise history) so athletes can self-manage their rehab without trainer involvement for routine check-ins. |
| **SOAP Note Editing** | Full edit and delete capability for existing encounter records. The current version supports create/read only; editing is the most-requested trainer feature from initial interviews. |
| **Appointment Scheduling** | A dedicated appointments table and calendar view to replace the current encounter-based weekly planner, enabling true forward scheduling with conflict detection. |

---

## Long-Term Vision — V3+

More ambitious directions that require significant infrastructure investment or third-party integrations.

| Feature | Description |
| :--- | :--- |
| **Mobile App (React Native)** | Native iOS/Android app for sideline use with offline sync, so trainers can document injuries in the field without a reliable network connection. |
| **AWS Transcribe Medical** | Replace the current general-purpose OpenAI Whisper integration with AWS Transcribe Medical — a HIPAA-eligible service — to bring voice-to-SOAP transcription into full compliance. |
| **Predictive Analytics** | ML-based injury risk scoring derived from training load, HEP adherence, and clearance history, surfaced as a trainer dashboard alert before injuries occur. |
| **Biometric Integration** | Apple Health and Google Fit data import so rehab outcomes can be correlated with sleep, heart rate, and activity data from athlete wearables. |
| **Telehealth Consults** | Embedded secure video consult allowing athletes to connect with the trainer remotely — particularly valuable for off-season and travel scenarios. |
| **Multi-Institution SaaS** | Tenant-isolated deployments supporting one instance per school, enabling the platform to scale beyond a single athletic program as a subscription product. |

---

## Known Limitations of the Current Version

| Limitation | Details |
| :--- | :--- |
| **SQLite single-user storage** | SQLite is not suitable for concurrent multi-trainer access. A production deployment would require migrating to PostgreSQL or another multi-user database. |
| **Non-HIPAA voice transcription** | The current Whisper integration uses OpenAI's general-purpose API, which does not carry a HIPAA Business Associate Agreement. Voice transcription should be treated as a convenience feature, not a compliant workflow until replaced. |
| **Manual QA only** | No automated test suite exists. All verification was performed by hand during development sprints. A regression suite is a prerequisite for any public release. |
| **No data export or EHR integration** | Athlete records cannot be exported to standard formats (HL7 FHIR, CSV) or connected to external Electronic Health Record systems used by university health centers. |

---

*CIS 4390 Capstone Project — Spring 2026 | Kamron Loera*
