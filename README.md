#  EduShield — verifying trust, one login at a time.

**PS 12 · SDG 4 (Quality Education) & SDG 16 (Peace, Justice & Strong Institutions)**
**Team Innovix** — N. Preeti, Siddhi, Siddhi Jagtap, Akshada Thube ,Aarya Kale · AIT, Pune

## Problem

Cloned ERP, webmail, and scholarship login pages impersonate official college
portals, enabling phishing attacks and credential theft against students
during high-stakes windows (exams, admissions, scholarships).

## Solution

EduShield is a **Chrome extension (Manifest V3)** that detects cloned college
login pages in real time using **URL, DOM, and form-structure similarity
analysis**, and warns the user before they type a password into a page that
looks like a trusted portal but isn't.

Everything runs **locally in the browser** — no page content, credentials, or
browsing history ever leaves the device. A small optional backend exists only
to let institutions share fingerprints with each other.

## How it works

1. **Official fingerprinting** — you (or your IT team) register the real
   login page once. EduShield extracts a fingerprint: DOM tag-structure
   histogram, form field types/count, page title, and image alt text — never
   passwords or personal data.
2. **Real-time comparison** — every page with a password field is fingerprinted
   the same way and compared against the trusted registry using:
   - Levenshtein-based domain/title similarity
   - Jaccard similarity over DOM tag structure
   - Form field-type & count similarity
3. **Risk scoring** — if a page is highly similar to a trusted fingerprint
   **but served from a different domain**, EduShield raises a 0–100 risk
   score and, above threshold, shows a blocking warning banner and confirms
   before any credential submission.
4. **Privacy-first** — all fingerprinting and comparison happens in
   `chrome.storage.local`. No server or GPU required for core detection.

## Repository structure

```
edushield/
├── extension/              # The Chrome extension (Manifest V3) — the actual product
│   ├── manifest.json
│   ├── background.js       # Service worker: scan log, notifications, badge
│   ├── content.js          # Runs on every page, fingerprints + warns
│   ├── popup.html/js       # Toolbar popup: current-tab status + recent scans
│   ├── options.html/js     # Register/manage trusted institutional login pages
│   ├── lib/fingerprint.js  # Fingerprinting + similarity scoring engine
│   └── icons/
├── backend/                 # OPTIONAL Flask API for cross-institution fingerprint sync
│   ├── app.py
│   └── requirements.txt
├── .env.example
├── LICENSE
└── README.md
```

## Installation (extension)

1. Clone this repo.
2. Open `chrome://extensions` in Chrome/Edge/Brave.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** → select the `extension/` folder.
5. Open the extension's **Options** page and register your institution's real
   login page URL(s) (ERP, webmail, scholarship portal).
6. Browse normally — EduShield checks every page with a login form in the
   background.

## Installation (optional backend)

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python app.py           # runs on http://localhost:5000
```

Endpoints:
| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| GET | `/api/fingerprints` | List shared trusted fingerprints |
| POST | `/api/fingerprints/<domain>` | Institution publishes its official fingerprint |
| DELETE | `/api/fingerprints/<domain>` | Remove a fingerprint |
| POST | `/api/detections` | Log an anonymous phishing detection (domain + risk score only) |
| GET | `/api/detections` | Recent detections feed (for an admin dashboard) |

## Key features

-  Official fingerprinting of trusted login pages
-  Real-time DOM + form + domain similarity detection
-  Spoofed/lookalike domain detection
-  Instant blocking warning banner + submit-time confirmation
-  Fully local, privacy-first detection (no server required)
-  Optional backend for multi-institution fingerprint sharing

## Feasibility (from project design)

- **Technical:** Chrome Extension (Manifest V3) + proven similarity algorithms
- **Resource:** Fully client-side; no server/GPU/cloud required for core detection
- **Implementation:** Modular architecture (`lib/fingerprint.js` is reusable/testable)
- **Cost:** Low-cost; backend is optional
- **Deployment:** Adaptable to any educational institution by adding its domain

## Impact

- **Students:** protected before credentials leak, especially during exam/scholarship windows
- **College IT/Security teams:** fewer credential-compromise incidents, lower helpdesk load
- **Institutions:** prevents identity fraud tied to spoofed portals — a reusable model for any institution

## Future scope

- Mobile support (Android & iOS)
- AI-based detection of advanced/novel phishing patterns
- Cross-college threat intelligence sharing (via the backend registry above)
- Multi-browser support (Chrome, Edge, Firefox, Safari)
- Admin dashboard for live alerts and phishing analytics

## License

MIT — see [LICENSE](LICENSE).
