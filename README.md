# AutoAttend — Intelligent Attendance Console (FRAS Showcase App)

AutoAttend is a browser-based Facial Recognition Attendance System (FRAS) showcase prototype demonstrating an end-to-end supervised attendance workflow — from live session capture and duplicate prevention to human-in-the-loop review, auditable corrections, and exportable reports.

## Key Features

- **Operator Overview Dashboard:** Daily attendance metrics, 7-day class engagement chart, upcoming class schedule, recent events, and recognition pipeline status.
- **Supervised Live Session:** Start and close class sessions (`Computer Networks · CSIT-301`, `Database Management · CSIT-305`), optional webcam preview with live face-detection status (using the browser's built-in `FaceDetector` Shape Detection API where available), and simulated recognition cycling through confirmed, uncertain, unknown, and duplicate outcomes.
- **Duplicate Attendance Prevention:** Prevents recording duplicate present entries for the same student within a session run.
- **Human-in-the-Loop Review Queue:** Routes low-confidence / ambiguous matches below the decision threshold (82%) to an authorized review queue for manual approval or rejection.
- **People & Enrolment Directory:** Search and filter enrolled students, enrol new identities with consent tracking, and export the directory.
- **Attendance Reports & Export:** View per-session and overall attendance (`Present`, `Pending review`, `Absent`), filter records, print reports, or export CSV files.
- **Audit Log & Trust Centre:** Time-ordered audit trail of session, identity, correction, and export actions, plus privacy, data minimization, and deployment readiness checklist.
- **Browser-Local Persistence:** Stores demo state in `localStorage` (`autoattend-state-v2`) with one-click demo data reset.

## Project Structure

```text
AutoAttend-FRAS-Showcase-App/
├── README.md
└── autoattend/
    ├── .openai/
    │   └── hosting.json     # Static hosting configuration (dist/)
    ├── README.md            # Component-level notes
    └── dist/
        ├── index.html       # Main application markup
        ├── styles.css       # Console styling & layout
        └── app.js           # Client-side state, webcam/FaceDetector, and workflow logic
```

## Run Locally

No build step or backend server is required. Serve the static `autoattend/dist` directory over `localhost` (required if you want to enable the webcam preview):

```bash
npx serve autoattend/dist
```

Or open `autoattend/dist/index.html` directly in a modern browser (camera access is optional; simulated recognition controls work without a camera).

## Demo Walkthrough

1. Go to **Live session** and click **Start session**.
2. Optionally click **Enable camera** (on Chromium-based browsers with `FaceDetector` support, recognition checks for a single face in frame).
3. Click **Recognize next** to simulate confirmed, uncertain, unknown, and duplicate observations.
4. Open **Review queue** to approve or reject uncertain observations.
5. Open **Reports** to filter by session or status (`Present`, `Absent`, `Pending review`) and export CSV or print.
6. Open **Audit log** to inspect traceable administrative actions.

## Disclaimer

This application is a functional frontend workflow demonstration. Identity recognition outcomes are simulated in the browser and no facial images or biometric templates are stored. Production deployment requires a validated biometric recognition and liveness model, institutional consent, and privacy/retention governance.
