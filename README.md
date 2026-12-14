# Prototype — NEMA platform

Web platform (AR/FR) for the NEMA salinity-treatment system for date-palm farms.
Static single-file app (`index.html`), deployed on Vercel.

## Real data vs demo
- **NM-001 = the real NEMA prototype**, read-only from Firebase Realtime Database (REST, every 10 s; 24 h history every 5 min).
  Real values: TDS of the tank (one probe), pH, temperature, tank level, pump state, history, alerts.
  The platform never writes to Firebase: threshold and pump are controlled from the NEMA mobile app.
- **NM-002…NM-004 and the mixing simulator are a demo/vision** (simulated data, clearly labelled "Démo").
- Not measured yet: TDS before/after, rejection rate, blending, m³ and brine.

## Connect to Firebase (per browser, never in the public file)
- Paramètres → "Connexion Firebase (lecture seule)", or open the page with `?fb=https://<db>.firebasedatabase.app`
- `?fb=off` or "Déconnecter" to go back to full demo.

## Run locally
    python -m http.server 8000      # then http://localhost:8000

## Tests
In-app page "Tests système": 29 unit tests of the pure logic (`core`).

## Security note
The Firebase database rules are still open. Secure them (Email/Password auth + per-path rules) before sharing the live link publicly.
