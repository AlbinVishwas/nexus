# Nexus

A verified organisation-to-organisation resource allocation platform. NGOs and organisations raise tickets for what they need, AI-assisted matching recommends contributors with the right resources, and every delivery is tracked with proof until it closes.

**Team project.** This is my fork of [dhrupad777/Nexus](https://github.com/dhrupad777/Nexus).

## How it works

| Step | What happens |
| --- | --- |
| 1. Onboard | An organisation signs up and an admin approves it. |
| 2. List or request | Organisations list resources, or raise a ticket describing a need. |
| 3. Match | Gemini embeddings match tickets to suitable resources and show them on each contributor's dashboard. |
| 4. Pledge | Contributors pledge against a need and the host approves or rejects each pledge. |
| 5. Deliver | The host uploads photo proof and contributors sign off. |
| 6. Close | The ticket closes after every contributor signs off, inventory is updated and badges are issued. |

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Auth and data | Firebase Auth, Cloud Firestore, Firebase Storage |
| Backend | Firebase Cloud Functions |
| AI | Gemini API (onboarding chat and semantic embeddings) |
| Testing | Vitest with the Firebase emulators |

## Project structure

```
app/          Next.js pages and routes
components/   Shared UI components
functions/    Cloud Functions: callables, triggers and scheduled jobs
lib/          Schemas, auth and shared utilities
scripts/      Seed and admin scripts
tests/rules/  Firestore security rules tests
docs/         Architecture, diagrams and test guides
```

## Run locally

You need Node.js, the Firebase CLI and your own Firebase project, with its settings in `.env.local`.

```bash
npm install
npm run dev        # http://localhost:3000
npm run emu        # Firebase emulators
npm run emu:rules  # security rules tests
```

## Documentation

See the [architecture](docs/ARCHITECTURE_DIAGRAM.md) and the [flow and use case diagrams](docs/PROJECT_DIAGRAMS.md).
