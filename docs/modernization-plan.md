# teaser: modernization plan for tease

`tease` is a version control system with a web interface, built in 2022 as a graduation project.
This plan turns it into a modern application, `teaser`.

## Current state

### Communication is all synchronous HTTP, with fixed addresses

- A push in `storage_service` waits for the stats service to answer before it finishes.
  The call uses `.expect(...)`, so if stats is down the push request crashes, even though the commits were already saved.
- Before every push and pull, storage asks `RepoService` over HTTP whether the user has access.
- `RepoService` sends emails by calling the Python service at `0.0.0.0:30000`.
- Addresses like `localhost:8083` and `localhost:8081` are written into the code, so services can't run anywhere else, including in containers.
- Expiring collaborator invites is a weekly in-process job (`gocron`), lost if the service restarts.

### Docker is only used for the databases

- Three separate compose files, one per database, using `postgres:latest` and `mongo:latest`.
- The Mongo volume is mounted at `/var/lib/mongo/data`, but Mongo stores data in `/data/db`: stats data is never persisted.
- No service has a Dockerfile. `start.sh` opens six GNOME terminal tabs and runs `sudo docker-compose`.
- Database passwords sit in both the compose files and the committed `.env` files.

### Other

- Repos are stored at a relative path, `source/<user>/<repo>`, so their location depends on the folder storage was started from.
- All services check tokens using shared secret keys, so any service that holds one can also create valid logins.
- No tests, which matters most for diff and merge.
- `email_service/main.py` has SMTP credentials written into it; `.env` files with DB passwords and JWT keys are committed.
- Dependencies are from 2022: Go 1.19, Rocket `0.5.0-rc.2`, Create React App (discontinued), react-query v3, pydantic v1.

## Target architecture

**Languages:** Rust only. The diff, merge and object code is the valuable part, and it's already Rust shared by the CLI and storage.
Users, repos and stats are simple database work. Email is about 50 lines of Python.

| Component | Job |
|---|---|
| `api` (Rust, Axum) | Users, login, repos, collaborators and stats queries. One Postgres database with a schema per area. |
| `storage` (Rust) | Push, pull and clone, using the shared `tease_common` code. Objects in S3-compatible storage (MinIO locally). |
| `worker` (Rust) | Handles events: commit stats, clone counts, emails, invite expiry. |
| NATS JetStream | Carries events such as `RepoPushed`, `RepoCloned`, `CollabInvited`, `UserRegistered`. |

- **Synchronous** only where the user waits: login, push, access checks. Everything else becomes an event.
- **Outbox:** `api` stores each event in the same transaction as the change; a relay publishes it.
- **Login:** `api` signs tokens with a private key; other services verify with the public key.
- **No Mongo:** stats move to a Postgres table.

## Phases

Each phase leaves the app working.

1. **Clean up and add safety nets**
   - Remove committed secrets, add `.env.example` files, rotate anything reused elsewhere.
   - Tests for diff, merge and object hashing before changing anything else.
   - CI that builds and tests.
2. **Fix Docker**
   - One root `compose.yaml`, multi-stage Dockerfiles per service.
   - Pinned image versions, health checks, start only when dependencies are healthy.
   - All addresses from configuration; fix volumes.
   - Replace `start.sh` with `docker compose up` / `docker compose watch`.
3. **Update dependencies in place:** Rust edition 2024, current Rocket or Axum, `reqwest`, `clap` 4, current Go libraries for now.
4. **Add the broker and events:** NATS and the outbox; switch stats, clone counts and email to events. Pushes stop depending on stats.
5. **Merge the backend:** port the Go services into `api` one area at a time, starting with stats. Move data into one Postgres. Remove Go and Python.
6. **Object storage and key-pair login.**
7. **Frontend:** Vite instead of Create React App, TanStack Query v5, API client generated from an OpenAPI spec.
8. **Observability:** structured logs, OpenTelemetry traces following a push through the broker, Grafana in compose.

## CI: teaser's own pipelines

After phase 4, so it can build on the broker. A self-hosted CI for teaser repos, for learning how runners, job queues and sandboxing work.

### First version

1. **Pipeline file:** a repo contains `.teaser/pipeline.yml`, listing steps, each with a container image and commands.
2. **Trigger:** `storage` publishes `RepoPushed`; a `ci` service reads the pipeline file at that commit and queues a job.
3. **Runner:** a separate program pulls jobs from NATS, checks out the commit, and runs each step in a fresh Docker container.
4. **Logs and results:** the runner streams output back; the frontend shows each run, its logs, and a pass/fail status per commit.

### Decisions

- **Own format, not GitHub Actions syntax.** Supporting reusable `uses:` actions is a very large job.
- **Sandboxing:** the runner executes whatever is in the repo. Run only your own repos, keep jobs in containers with no access to the host or the Docker socket, and limit CPU, memory and run time.
- **Runner separate from the services**, so it can later run on another machine.

### Later

- Caching between runs, artifacts, secrets for jobs.
- Triggers for branches, tags and schedules.
- Several runners, with jobs matched to runners by labels.

## Open decisions

- Portfolio piece (keep the broker and events) or something to run for yourself (one service with a database job queue, no NATS).
- Rust only (recommended) or keep Go for the services; only phase 5 changes.
