# PBT-Poll

A web application — designed to be embedded in a native mobile app (Android + iOS) — for administering and evaluating a **Process-Based Therapy (PBT) self-assessment questionnaire**.

This is **not** a simple survey. It is a **clinical diagnostic tool**: the patient completes the same questionnaire **before, during, and after** the therapeutic journey, and the clinician analyses the longitudinal evolution of the answers to measure the effectiveness of the therapy and adjust it — much like a clinical exam that informs the physician about the outcome of a treatment.

---

## What is Process-Based Therapy (PBT)?

Process-Based Therapy is *"a modern psychotherapy framework that focuses on identifying and changing the core psychological processes contributing to emotional suffering and behavioral problems."* Instead of asking *"What disorder does this person have?"*, PBT asks *"What processes are keeping this person stuck?"*[^pbt]

A few properties of PBT shape the design of this application:

- **Idiographic, not normative.** PBT evaluates *the individual over time* rather than comparing them against a population average. The diagnostic value lies in the **delta between administrations** (pre / during / post), not in the absolute score of a single completion. Treatment plans are *"customized […] based on a person's emotions, thinking patterns, behaviors, social environment, trauma history, stress responses, goals and values."*[^pbt]
- **Process-oriented (EEMM).** Questionnaire items map psychological *processes* — affect/emotion, cognition, attention, self, motivation, and overt behavior — read through variation / selection / retention and context, across biophysiological, psychological, and sociocultural levels (the **Extended Evolutionary Meta-Model**). A single item is never isolated: it belongs to a **dimension/process**, because the clinician's analysis aggregates by process, not by individual question.
- **Adaptive, not protocol-locked.** Unlike traditional therapies that follow *"rigid treatment manuals,"* PBT lets the clinician *"adapt interventions dynamically based on client progress, emotional needs, environmental factors, and therapy response patterns,"* synthesising evidence-based techniques from CBT, ACT, DBT, mindfulness, exposure, and compassion-focused approaches.[^pbt]

### Three distinct actors

- **Patient** — completes the questionnaire.
- **Professional / therapist** — interprets results and reviews the longitudinal trend; does not complete the questionnaire.
- **Administrator** (potential) — manages the platform.

Their permissions and views are deliberately kept separate from the start.

---

## Sensitive health data (a cross-cutting constraint)

The data collected are **health data (a special category under the GDPR)**. Every decision about persistence, logging, synchronisation with the native app, analytics, and telemetry must be weighed against: data minimisation, encryption at rest and in transit, EU hosting, explicit consent, and the right to erasure. No third-party service that exfiltrates questionnaire answers is introduced unless it is an explicit, documented decision.

---

## Tech stack

| Layer | Choice | Notes |
| --- | --- | --- |
| **Frontend** | React + TypeScript, built with **Vite** | Rendered inside a **WebView** in the native app → optimise bundle size and footprint; avoid heavy dependencies. |
| **Backend** | BaaS, assumed **Supabase** (Postgres + Row-Level Security + EU hosting) | RLS policies isolate data per patient/therapist **at the database level**, not just client-side. Revisable — switching to Firebase would require re-evaluating health-data compliance. |
| **Native integration** | **To be defined** (WebView + JS bridge, Capacitor, or PWA) | Until decided, every access to native capabilities is isolated behind an abstraction (e.g. a `native-bridge` module) so the choice does not permeate the UI. |

---

## Getting started

> **Project status: greenfield.** The Vite scaffolding is not in place yet. The commands below apply once the project is initialised (`npm create vite@latest` with the `react-ts` template). Adjust them to the package manager actually in use.

```bash
npm install            # install dependencies
npm run dev            # Vite dev server with HMR
npm run build          # production build (type-check + bundle)
npm run preview        # serve the production build locally
npm run lint           # ESLint
npm test               # test runner (Vitest recommended with Vite)
npm test -- <pattern>  # run a single file/test by pattern
```

For local Supabase (if adopted): `supabase start` / `supabase db reset`, with migrations under `supabase/migrations/`.

---

## Architecture notes

- **The questionnaire structure is data, not code.** Items, EEMM dimensions, and response scales are defined as versioned schema/configuration, so changing the questionnaire does not require an app release. Historical completions must remain interpretable even as the questionnaire evolves → **version the questionnaire definition** and bind each completion to the version it was produced with.
- **Offline-first is plausible.** In a mobile WebView, connectivity is not guaranteed during a completion. Consider local persistence of in-progress answers and deferred synchronisation.
- **Patient and therapist views are separate.** The completion experience and the longitudinal-analysis experience are distinct; they are not forced into the same component hierarchy.

---

## References

[^pbt]: Adil Farooq, *"Process Based Therapy PBT: The Modern Psychology Approach"*, Psychiatry Magazine. <https://psychiatrymagazine.com/process-based-therapy-pbt/>
