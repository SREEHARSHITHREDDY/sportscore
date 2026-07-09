# SportScore

A sports booking platform that connects players and coaches, built with Flutter (mobile frontend) and Spring Boot (backend API).

## Overview

SportScore lets users book sessions with coaches or players based on sport, availability, and skill level. It covers role selection (player/coach), listing and discovery, slot-based scheduling, and a streamlined booking flow.

## Tech Stack

- **Frontend:** Flutter (Dart)
- **Backend:** Spring Boot (Java)
- **Database:** *TBD (e.g. PostgreSQL / MySQL)*
- **Auth:** *TBD (e.g. Firebase Auth / JWT)*
- **State management (Flutter):** *TBD — not yet decided, don't add a library without flagging it first*
- **Other:** Firebase (initialization/config in progress)

## Features (Planned / In Progress)

- Role selection (Player / Coach) onboarding
- Player and coach listing with filters
- Coach profile pages with booking CTA
- 7-day slot picker (morning/evening grouping)
- Slot notification waitlist system
- Booking confirmation flow

## Project Status

🚧 Actively in development — UI/UX design and backend API are being built in parallel.

## Getting Started

> ⚠️ `frontend/` and `backend/` aren't scaffolded in the repo yet. The steps below reflect the intended setup once they land — not something you can run today.

### Prerequisites
- Flutter SDK (latest stable)
- JDK 17+
- *(Add DB/setup instructions here as they're finalized)*
- Firebase config files (`google-services.json` / `GoogleService-Info.plist`) — not checked into the repo; get these from the project owner once Firebase setup is finalized

### Setup (planned)
```bash
git clone <repo-url>
cd sportscore

cd frontend
flutter pub get
flutter run

cd ../backend
./mvnw spring-boot:run
```

## Folder Structure (planned)
sportscore/
├── frontend/     # Flutter app
├── backend/      # Spring Boot API
├── CLAUDE.md     # AI assistant conventions
└── README.md

Currently in the repo: `CLAUDE.md`, `README.md`, `LICENSE`, `.gitignore`. `frontend/` and `backend/` will be added as the code is scaffolded.

## Contributing

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (`type(scope): description`). See [CLAUDE.md](CLAUDE.md) for full conventions and layered-architecture guidelines.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Author

Choudavaram Sree Harshith Reddy — B.Tech CSE (AIML), Woxsen University

## Contact

*(Add preferred contact method here — e.g. email, GitHub issues, LinkedIn)*