# Biotech Scale-up Readiness Desk

## One-sentence benefit

Helps biotech teams turn promising research into safe, investment-ready production plans.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Biotech Scale-up Readiness Desk](docs/screenshot.png)

## Main features

- See biotech scale-up programmes in one shared view.
- Search by programme, owner, or progress.
- Add a new programme and set its priority.
- Move work through draft, review, and approval.
- See readiness, urgent blockers, and clear service states.

## Technology used

Vue, TypeScript, Pinia, Vue Router, Vite, Spring Boot, and Java.

## Installation instructions

Install Node.js 20 or newer and Java 21. Run the Java service and browser application in separate terminals.

```bash
cd backend
mvn spring-boot:run
```

```bash
npm ci
npm run dev
```

Open `http://localhost:5173`.

## Commercial licensing/contact

For commercial use, licensing, or a tailored demonstration, contact [Amitesh2022](https://github.com/Amitesh2022).

## Business problem and users

Biotech organisations often struggle to connect research, testing, manufacturing, investment, and market preparation. Scientists, operations teams, investors, health organisations, and public programmes use this desk to see blockers and coordinate next steps.

## Key workflows

Review programmes, search for a technology, add a scale-up plan, give it an owner and priority, and move it forward when readiness checks are complete.

## Vue highlights

Vue provides separate views, shared information, reusable screen sections, smooth updates, and clear search and form behaviour. Automated checks cover shared information and important actions.

## Java backend highlights

The Java service lists, searches, creates, and updates real programme records. It checks requests, returns clear errors, provides a health check, and includes Java tests.

## Architecture and state flow

The browser calls the Java service. The service checks and stores each programme, then sends the result back so the shared screen updates for the user.

## Accessibility and responsive behaviour

Controls have clear names, status is shown with words as well as colour, keyboard use is supported, and the layout adapts to small and large screens.

## Verification commands

```bash
npm test -- --run
npm run build
cd backend && mvn test package
```

## Structure

- `src` contains the Vue application, shared store, views, and tests.
- `backend` contains the Java service and tests.
- `docs` contains the screenshot and product demo.

## Tradeoffs

The example stores information in memory for quick setup. A production version would add secure accounts, a database, evidence files, detailed permissions, and audit history.

## Roadmap

Add clinical and safety milestones, manufacturing capacity planning, funding rounds, review committees, multilingual reporting, and partner access.

