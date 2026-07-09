# CLAUDE.md

This file guides Claude Code (and any AI assistant) when working in this repository.

## Project

SportScore — a sports booking platform connecting players and coaches.

## Stack

- **Frontend:** Flutter (Dart), organized by feature (screens, widgets, models, services)
- **Backend:** Spring Boot (Java), REST API
- **Database:** *TBD*
- **State management (Flutter):** *TBD (e.g. Provider / Riverpod / Bloc)*

## Folder Structure

```
sportscore/
├── frontend/
│   ├── lib/
│   │   ├── screens/
│   │   ├── widgets/
│   │   ├── models/
│   │   └── services/
├── backend/
│   ├── src/main/java/...
│   │   ├── controller/
│   │   ├── service/
│   │   ├── repository/
│   │   └── model/
```

## Conventions

### General
- No fabricated/placeholder data in UI — use real or clearly-labeled sample data only.
- Prefer clean, minimal UI over content-heavy screens.
- Design style: minimalistic, iOS-style, glassmorphism-friendly, subtle motion where relevant.

### Flutter (frontend)
- One widget per file where reasonable; keep widgets small and composable.
- Use consistent naming: `snake_case.dart` filenames, `PascalCase` class names.
- Avoid deeply nested widget trees — extract into named widgets.

### Spring Boot (backend)
- Layered architecture: Controller → Service → Repository → Model.
- Entity/field names should be descriptive and unambiguous (e.g. `coachUser` / `requestingUser`, not generic `coach`/`user`).
- Use DTOs for API request/response payloads rather than exposing entities directly.

### Commits
- Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`
- Common types: `feat`, `fix`, `docs`, `chore`, `refactor`, `style`, `test`

## What Claude Code Should Do

- When asked to review code, check for: naming clarity, unnecessary complexity, and UI clutter.
- When generating UI, avoid fabricated data and keep layouts clean.
- When editing backend code, preserve layered architecture and naming conventions above.
- Flag any hardcoded secrets, API keys, or credentials immediately.

## What Claude Code Should Avoid

- Don't introduce new state management libraries without flagging it first.
- Don't rename existing entity fields without calling out the change explicitly.
- Don't add dependencies without listing them in the response.