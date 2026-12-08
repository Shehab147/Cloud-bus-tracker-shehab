# Cloud Bus Tracker — Shehab's proof of work

This is Shehab's individual proof-of-work repository for the Cloud Computing and Cloud Security coursework. It contains the Routes and Stops service, shared authentication, frontend pages, tests and documentation from the team project. It is not the complete three-service team submission.

- Team repository: https://github.com/azzamshaaza-arch/Cloud-Bus-Tracker
- Team branch: [shehab](https://github.com/azzamshaaza-arch/Cloud-Bus-Tracker/tree/shehab)
- Original implementation: [6c4cf3d — Auth](https://github.com/azzamshaaza-arch/Cloud-Bus-Tracker/commit/6c4cf3d1f0c526eca8b06b427df3e63ffe5ed90e)
- Personal repository: https://github.com/Shehab147/Cloud-bus-tracker-shehab

## Work included

- Route listing, search and details with ordered stops.
- Admin creation, editing and deactivation of routes and stops.
- Student registration, login, logout, hashed passwords, database sessions, role checks and login throttling.
- Browser forms, shared API helper, navigation and Leaflet/OpenStreetMap integration.
- Input validation, security headers, safe errors, logging and audit adapters.
- Backend and DOM tests, REST Client requests, Postman collection and live security test tooling.
- Necessary updates to shared packaging, gateway routes and IAM configuration.

The service code is copied from the original contribution. Existing deployment support is included so the service can be run with Floci; those files are explicitly labelled as reused team work in [provenance.json](provenance.json). Leaflet is third-party software with its license retained. Teammates' deployment screenshots and load tests are not presented as Shehab's evidence.

## Verification and running locally

On 8 December 2026, all **26 automated tests passed** in the source checkout before copying. The copied source files were verified by SHA256. See [verification output](evidence/personal-copy-tests.txt). The older evidence/shehab-tests.txt is preserved from the original commit and records its earlier 21-test run. Tests use a DynamoDB command fake and jsdom; these results do not assert a live Floci deployment or completed integration with other services.

```sh
cd backend
npm ci
npm test
```

To run the service, start Floci, copy backend/.env.example to backend/.env, configure the local floci profile, and run `npm run setup:shehab` from backend. Set ADMIN_EMAIL and ADMIN_PASSWORD only in the ignored environment file, then run `npm run seed:admin`. Start the API with `npm start`; in a separate terminal at the repository root run `python3 -m http.server 8080 --directory frontend`. Open http://localhost:8080.

Detailed setup and deployment instructions are in [the team setup guide](docs/team-setup.md). No .env, live credentials, node_modules, Lambda archive or copied .git directory is included.

## Submission evidence

See [contribution and handoff](docs/shehab-contribution.md), [API contract](docs/api-contract.md), [shared interfaces](docs/interfaces.md), and [security test records](docs/security-tests.md).

This snapshot preserves the original team commit link, not a fabricated personal commit history. Commit future work to this repository as it develops and keep the team branch updated. Add actual PR links, personal screenshots and deployed security evidence when available. Full integration and deployment remain in the team project; the announcement says the personal proof-of-work repository need not be a working whole project.

The supplied announcement explicitly requires Floci. It also contains conflicting repository visibility wording: “All repositories must be public” and “One private repository per member.” This copy does not change GitHub visibility or resolve that contradiction; confirm the personal repository visibility with the module team if necessary.
