# AI Code Review MVP

Single-developer project to build an MVP that lets users upload code, run an AI (mock) analysis, and view a structured report.

- Frontend: React (JavaScript/JSX), Module SCSS, React Router, Vite
- Backend: Spring Boot 3 (Java 17), Spring Security (JWT), JPA/Hibernate
- DB: H2 (dev), MariaDB (prod planned)
- Versioning: Semantic Versioning; see `release/` notes

## Quick Start
- Frontend: `npm i && npm run dev`
- Backend: `./mvnw spring-boot:run`

## API Docs
- Human-friendly: `docs/api-spec.md`
- OpenAPI (YAML): `docs/api-spec.yaml`

## Documentation (ignored from Git per request)
The following planning and documentation directories are intentionally excluded from version control:
- `commit-plans/`
- `daily-plans/`
- `docs/`
- `release/`
- `sprints/`

If you want to include them later, remove them from `.gitignore` and commit as needed.

## License
TBA (MIT recommended)
