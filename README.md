# Rotten Potatoes

[![CI](https://github.com/bigjackCN/music-review-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/bigjackCN/music-review-platform/actions/workflows/ci.yml)

A music review platform: browse albums, see a ranking based on how many reviewers liked each one, and sign in to rate and review.

**Live demo (Render + Neon):** https://music-review-platform-1-b10g.onrender.com

**Azure deployment:** https://frontend.agreeableflower-f9e1d6c0.westus.azurecontainerapps.io
Sign in with `alice` / `demo12345`, or register your own account. The free Render backend spins down after inactivity, so its first request may take about a minute to wake up.

![Home page](docs/screenshots/index.png)

## Features

- Album ranking by share of positive reviews, plus a grid of all albums
- Album detail page with cover art, track list and reviews
- Register and sign in (JWT); write, edit and delete your own review (1 to 5 stars)
- Light and dark theme, following the system setting

## Tech stack

| Layer | Used |
| --- | --- |
| Backend | Java 21, Spring Boot 4, Spring Security, MyBatis, JWT |
| Database | PostgreSQL 16 |
| Frontend | React 19, Vite |
| Serving | React/Vite static site or nginx container; Spring Boot API |
| Deploy | Render + Neon PostgreSQL; Azure Container Apps + Azure Database for PostgreSQL |
| Tests | JUnit 5, Mockito, Testcontainers |

```
Browser ──HTTPS──> Render static site (React/Vite)
       └──HTTPS API──> Render web service (Spring Boot) ──TLS──> Neon PostgreSQL
```

## Run it locally

You need Docker. The whole stack:

```
docker compose --profile app up --build
```

Open http://localhost:8081. A fresh database is filled with sample albums, users and reviews (all sample data; every demo user has the password `demo12345`).

For development, start only the database and run the two apps yourself (Java 21, Maven, Node):

```
docker compose up -d postgres
cd backend && mvn spring-boot:run
cd frontend && npm install && npm run dev
```

The API is at http://localhost:8080 and the dev site at http://localhost:5173.

## API

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | returns a JWT |
| GET | `/api/albums/stats` | albums with review counts and ratings |
| GET | `/api/albums/{id}` | one album with its tracks |
| GET | `/api/ranking?limit=` | albums ordered by positive rate |
| GET | `/api/albums/{albumId}/reviews` | reviews of an album |
| POST | `/api/albums/{albumId}/reviews` | sign in required |
| DELETE | `/api/reviews/{id}` | sign in required, own reviews only |

## Tests

```
cd backend && mvn test
```

GitHub Actions runs the backend tests, the frontend lint and build, and both Docker image builds on every push and pull request.

Unit tests cover JWT handling and the review rules. An integration test starts a real PostgreSQL in a container (Docker must be running) and walks through register, login and review.

## Deployment

See [docs/neon-render-deploy.md](docs/neon-render-deploy.md) for the Render and Neon deployment steps, and [docs/azure-deploy.md](docs/azure-deploy.md) for the Azure deployment and its current resource details.

## Notes

- Reviews and users are made-up sample data. Cover art and previews come from the iTunes Search API.
- Planned: pagination and search, password reset.
