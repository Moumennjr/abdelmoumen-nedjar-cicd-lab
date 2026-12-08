# abdelmoumen-nedjar-cicd-lab

TP7 — CI/CD pipeline automation for a Flask + Redis visit-counter application.

## Application

`app.py` exposes a single route (`/`). Each request increments a `visits`
counter in Redis and returns a greeting that includes the value of the
`STUDENT_NAME` environment variable.

## Run locally with Docker Compose

```bash
docker compose up --build
# http://localhost:5000
```

## Automated tests

```bash
python -m pytest -v
```

`tests/test_app.py` replaces the Redis `incr` call with a stub so the test runs
without any external service.

## CI/CD pipeline

`.github/workflows/ci-cd.yml` runs on every push and pull request to `main`:

1. **test** — checkout, install Python 3.11 dependencies and run Pytest.
2. **build-and-publish** — runs only after `test` succeeds on a push to `main`;
   it logs in to GHCR with `GITHUB_TOKEN`, builds the image and pushes it as:

   - `ghcr.io/moumennjr/abdelmoumen-nedjar-cicd-lab:latest`
   - `ghcr.io/moumennjr/abdelmoumen-nedjar-cicd-lab:<commit-sha>`

## Retrieve the published image

```bash
docker pull ghcr.io/moumennjr/abdelmoumen-nedjar-cicd-lab:latest
```
