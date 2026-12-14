# LocalGuide Connect

A tour guide booking platform that connects travellers directly with local guides in Canada. Travellers can search, book and review tours; guides manage their tours and availability; administrators verify guides and manage users.

This was a 12-week Agile/Scrum project by a four-person team for a software engineering course at Douglas College (January to April 2026).

**My role (Zhi Kang):** Backend lead, responsible for the authentication and user module: registration, login, JWT access and refresh tokens, password reset and tourist profiles.

## Features

- **Travellers:** search guides and tours by location, date, language, category and price; request bookings; save favourites; leave reviews
- **Guides:** manage a profile, tours and availability; accept or decline booking requests; reply to reviews; apply for verification
- **Administrators:** review guide verification requests, manage users and view analytics
- **Security:** role-based access with Spring Security and JWT

Payments and notifications are simulated. The code uses stubs in place of a real payment gateway and email service, so no money moves and no email is sent. AI-assisted features were planned for a later phase and are not part of this version.

## Tech stack

| Area | Tools |
|---|---|
| Backend | Java 17, Spring Boot 3.3, Spring Security, Spring Data JPA |
| Frontend | Vue 3, Vite, Pinia, Element Plus, Axios |
| Database | H2 in memory by default, MySQL supported |
| Testing and CI | JUnit, GitHub Actions |
| API contracts | OpenAPI |

## Run locally

Requirements: Java 17 or later, Maven, Node.js 20 or later.

**Backend** (PowerShell), available at `http://localhost:8080/api/v1`:

```powershell
cd apps/backend
$env:JWT_SECRET = "localguide-dev-secret-please-change"
mvn spring-boot:run
```

**Frontend**, in a second terminal, available at `http://localhost:5173`:

```powershell
cd apps/web
npm install
npm run dev
```

The backend loads sample data at startup. Test accounts and a step-by-step walkthrough are in the [testing quickstart](./docs/team-testing-quickstart.md).

Run the backend tests with `mvn test` from `apps/backend`.

## Project structure

The backend and frontend are split into the same four modules, so team members could work in parallel:

| Module | Backend package | Frontend folder |
|---|---|---|
| Authentication and users | `authuser` | `auth-user` |
| Guides, tours, search and availability | `guidetour` | `guide-tour` |
| Bookings and payments | `bookingpayment` | `booking-payment` |
| Reviews, favourites and admin | `reviewadmin` | `review-admin` |

## Documentation

- [Project proposal 1](./docs/proposal1/LocalGuide-Group3-proposal.pdf)
- [Project proposal 2](./docs/proposal2/LocalGuide-Group3-proposal2.pdf)
- [API contracts](./contracts/openapi)
- [Module ownership](./docs/module-ownership.md)
- [Project document (Google Docs)](https://docs.google.com/document/d/1ccwN8AG62yl9nib6weKiWco2B2Lt0h56zSaBtOYWsWg/edit?tab=t.0)
- [Project video (Google Drive)](https://drive.google.com/file/d/1kuOv6p57LE3pItfNREmhj3w_pTsPurky/view?usp=drive_link)
