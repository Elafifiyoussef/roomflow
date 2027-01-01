# RoomFlow

[![CI](https://github.com/Elafifiyoussef/roomflow/actions/workflows/ci.yml/badge.svg)](https://github.com/Elafifiyoussef/roomflow/actions/workflows/ci.yml)

A small campus room-booking web app: view rooms, book a time slot, and cancel a booking, with booking rules enforced by the app.

Built for the Software Factory course project at ENSA Al Hoceima, using Matt Pocock's AI coding workflow.

## Stack

- Java 21, Spring Boot, Maven (wrapper included)
- Thymeleaf for the pages
- Spring Data JPA with an in-memory H2 database
- JUnit tests, run on every push by GitHub Actions

## Run it

```bash
./mvnw spring-boot:run # Windows: mvnw.cmd spring-boot:run
```

Then open http://localhost:8080.

## Test it

```bash
./mvnw verify # Windows: mvnw.cmd verify
```

This compiles the code and runs every test. It must pass before each commit.

## How it is built

The app is written by a coding agent (Codex), driven by the team with [Matt Pocock's skills](https://github.com/mattpocock/skills):

1. **Align:** the agent grills us about the client brief; the answers become a glossary and decision records.
2. **Spec:** the decisions are turned into a spec with user stories.
3. **Tickets:** the spec is cut into small vertical slices.
4. **Build:** one ticket per session, test first (red, green, refactor), reviewed before merge.
5. **Deliver:** demo, report and retro.

## Where things are

| Path | What it holds |
|------|---------------|
| `src/main/java/ma/ensa/roomflow/` | Application code, organised by feature |
| `src/test/java/ma/ensa/roomflow/` | Tests |
| `AGENTS.md` | Rules every agent session reads first |
| `docs/brief.md` | The client brief |
| `GLOSSARY.md` | Domain terms, used exactly in code and tickets |
| `docs/adr/` | Architecture decision records |
| `docs/grilling/` | Logs of the grilling sessions |
| `docs/log.md` | One line per work session |
| `docs/report.md` | Final report |
| `.agents/skills/` | The agent skills used by the team |

## Features

Added once the spec is written.