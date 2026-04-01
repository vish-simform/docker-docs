# Docker: Production Simulation Labs
> Goal: Build a production container mindset — not just "it runs on my machine" Docker literacy.  
> Fundamentals are assumed. Every scenario is implemented **twice**: raw Docker CLI first, then Docker Compose. This is intentional — Compose is just a declarative wrapper. Knowing what it replaces is the point.

---

## Mental Model: Two Distinct `localhost` Contexts

There are two separate `localhost` concepts at play across these scenarios. Conflating them is the most common source of confusion.

**`localhost` of the host machine (VPS / bare metal OS):**  
This is your server's loopback address. When you map a container port with `-p 3001:3001`, the host's `localhost:3001` reaches that container. This is how external tools, other processes on the same server, and your browser (on a VPS) access containers. This is what "communicate via localhost" means — all containers port-mapped to the host, talking through the host's loopback.

**`localhost` inside a container:**  
Refers to that container only. `curl http://localhost:3001` from inside the frontend container hits the frontend container's own loopback — not the backend. This is what breaks if you hardcode `localhost` as a service URL inside application code.

```
Scenario 1 — via host localhost (port-mapped, bare metal / VPS style):
  Host OS localhost:3000  →  [FE container]
  Host OS localhost:3001  →  [BE container]
  Host OS localhost:5432  →  [DB container]
  FE app code talks to BE via: http://localhost:3001   ← works because both are on host network
  Problem: DB is also exposed on host — no isolation

Scenario 2+ — via Docker network (internal DNS, production style):
  FE app code talks to BE via: http://backend:3001    ← Docker DNS, no host exposure needed
  DB is never reachable from host at all
```

The progression across phases is intentional: start with the VPS-style port-mapped approach (how most people first deploy), understand its limitations, then move to proper Docker networking. Both are valid for different contexts — the key is knowing which you're in and why.

---

## Repo Structure

```
monorepo/
├── frontend/
│   ├── Dockerfile
│   └── src/
├── backend/
│   ├── Dockerfile
│   └── src/
├── db/
│   └── init.sql                      # seed/schema, mounted at init
├── nginx/
│   └── nginx.conf                    # Phase 3+
├── docker-compose.yml                # base
├── docker-compose.override.yml       # dev overrides (auto-loaded)
├── docker-compose.prod.yml           # prod overrides
└── .env
```

---

## Phase 1A — Host Network / localhost Style (Bare Metal / VPS Simulation)

**Goal:** Simulate what "deploy to a VPS and run docker" looks like before you know about Docker networks. All containers port-mapped to host, communicating via host `localhost`. This is the starting point — understand it, then understand why you move away from it.

**How communication works here:**  
App config points to `http://localhost:<port>` because all containers are reachable on the host's loopback. The FE container's app code calling `http://localhost:3001` works because that request actually leaves the container, hits the host network, and gets routed to the backend container via port mapping.

**The tradeoff:** Every service is exposed on the host. DB is reachable on `localhost:5432` from anywhere on the server — no isolation. This is fine for a single-developer VPS, not fine for anything beyond that.

### Raw Docker CLI

```bash
# No custom network needed — all containers bind directly to host ports

# 1. Run DB — exposed on host localhost:5432
docker run -d \
  --name db \
  -p 5432:5432 \
  -e POSTGRES_USER=user \
  -e POSTGRES_PASSWORD=pass \
  -e POSTGRES_DB=appdb \
  -v db_data:/var/lib/postgresql/data \
  postgres:15-alpine

# 2. Build and run Backend — DB_HOST is host's localhost because BE reaches DB via host port
docker build -t app-backend ./backend

docker run -d \
  --name backend \
  -p 3001:3001 \
  -e DB_HOST=host-gateway \
  -e DB_PORT=5432 \
  app-backend
# Note: use --add-host=host-gateway:host-gateway OR host.docker.internal on Docker Desktop
# On Linux: --add-host=host-gateway:$(ip route show | awk '/default/ {print $3}')

# 3. Build and run Frontend — API URL is host's localhost
docker build -t app-frontend ./frontend

docker run -d \
  --name frontend \
  -p 3000:3000 \
  -e VITE_API_URL=http://localhost:3001 \
  app-frontend

# Verify from host
curl http://localhost:3000   # FE
curl http://localhost:3001   # BE
psql -h localhost -U user appdb  # DB directly accessible — the problem
```

> **`host-gateway` note:** On Linux Docker, containers cannot use `localhost` to reach the host. Use `--network=host` (removes isolation entirely) or `--add-host=host-gateway:host-gateway` with Docker 20.10+ which resolves to the host's bridge IP. On Docker Desktop (Mac/Windows), `host.docker.internal` works. This friction is exactly why Docker networks exist.

### Docker Compose

```yaml
# docker-compose.yml — host port mapping style
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - VITE_API_URL=http://localhost:3001   # host's localhost — works via port mapping

  backend:
    build: ./backend
    ports:
      - "3001:3001"
    environment:
      - DB_HOST=db        # Compose puts them on same default network anyway
      - DB_PORT=5432      # so service name DNS still works for BE→DB here
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"       # DB exposed on host — the key difference from Phase 1B
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: appdb
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

```bash
docker compose up --build

# Test: DB is directly reachable from host — this is the limitation
psql -h localhost -U user appdb
```

**What you learn:**
- Port mapping (`-p`) binds the container port to the host's network stack — `localhost:<port>` on the server reaches the container
- Every `-p` flag is a hole punched into host isolation
- `VITE_API_URL=http://localhost:3001` works for the browser client because the browser is on the host (or the user's machine pointing at the VPS IP) — not inside the container
- DB exposed on `localhost:5432` means any process on that server can reach it — no network-level protection
- Compose still creates a default bridge network for service-to-service DNS (BE→DB via `db` name works) — but FE→BE via `localhost` bypasses this entirely

---

## Phase 1B — Docker Network Style (Internal DNS, Proper Isolation)

**Goal:** Move all inter-service communication off host ports and onto a Docker bridge network. Services talk via DNS names. Only what needs to be public gets a host port.

### Raw Docker CLI

```bash
# 1. Create a shared network
docker network create app_net

# 2. Run DB — NO host port binding
docker run -d \
  --name db \
  --network app_net \
  -e POSTGRES_USER=user \
  -e POSTGRES_PASSWORD=pass \
  -e POSTGRES_DB=appdb \
  -v db_data:/var/lib/postgresql/data \
  postgres:15-alpine
# DB is not reachable from host at all — only from containers on app_net

# 3. Build and run Backend
docker build -t app-backend ./backend

docker run -d \
  --name backend \
  --network app_net \
  -p 3001:3001 \
  -e DB_HOST=db \       # Docker DNS — resolves to db container's IP on app_net
  -e DB_PORT=5432 \
  app-backend

# 4. Build and run Frontend
docker build -t app-frontend ./frontend

docker run -d \
  --name frontend \
  --network app_net \
  -p 3000:3000 \
  -e VITE_API_URL=http://backend:3001 \   # Docker DNS — not localhost
  app-frontend
```

**Verify DNS resolution:**
```bash
docker exec -it frontend sh
ping backend       # resolves to backend container IP on app_net
ping db            # resolves — both FE and DB are on app_net here
curl http://backend:3001/health

# Verify DB is NOT reachable from host
psql -h localhost -U user appdb   # should fail — no port mapping on db
```

### Docker Compose

```yaml
# docker-compose.yml
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - VITE_API_URL=http://backend:3001   # Docker DNS — service name
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "3001:3001"
    environment:
      - DB_HOST=db      # Docker DNS
      - DB_PORT=5432
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    # no ports: — DB is unreachable from host, internal only
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: appdb
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

```bash
docker compose up --build
```

**What Compose automated vs CLI:**
- Default bridge network created automatically — no `docker network create` needed
- Service key = DNS name — no `--name` flag required
- Volume declared at top level — no `docker volume create` needed

**Phase 1A vs 1B — the key differences:**

| Aspect | 1A (host localhost) | 1B (Docker network) |
|--------|--------------------|--------------------|
| FE → BE URL | `http://localhost:3001` | `http://backend:3001` |
| DB reachable from host | Yes (`-p 5432:5432`) | No (no port mapping) |
| BE → DB config | `host-gateway` / host IP | `db` (Docker DNS) |
| Isolation | None between services | DB protected from host |
| VPS use case | Quick single-server deploy | Correct baseline |

**What you learn:**
- The browser/client calling the API uses the host's address — not Docker DNS. `VITE_API_URL` must be something the browser can reach: host IP or `localhost` if browser is on the same machine. This is a common source of confusion with React/Vite apps.
- `DB_HOST=db` works in 1B because backend and DB are on the same Docker network — the backend process inside its container resolves `db` via Docker DNS
- Removing `-p` from a service is the correct way to take it off the host network — the container still exists and is reachable by other containers on the same Docker network

---

## Phase 2 — Network Segmentation

**Goal:** FE and DB should never speak directly. BE bridges both networks. DB is invisible to FE.

```
[Public]
    ↓
[FE] ── frontend_net ── [BE] ── backend_net ── [DB]
```

### Raw Docker CLI

```bash
# Create two isolated networks
docker network create frontend_net
docker network create backend_net

# DB — only on backend_net
docker run -d \
  --name db \
  --network backend_net \
  -v db_data:/var/lib/postgresql/data \
  -e POSTGRES_USER=user \
  -e POSTGRES_PASSWORD=pass \
  -e POSTGRES_DB=appdb \
  postgres:15-alpine

# Backend — start on one network, then connect to the second
docker run -d \
  --name backend \
  --network frontend_net \
  -e DB_HOST=db \
  app-backend

docker network connect backend_net backend
# backend is now on both networks — can reach db AND be reached by fe

# Frontend — only frontend_net
docker run -d \
  --name frontend \
  --network frontend_net \
  -p 3000:3000 \
  -e VITE_API_URL=http://backend:3001 \
  app-frontend
```

**Verify isolation:**
```bash
# FE cannot reach DB
docker exec -it frontend ping db        # should FAIL — no route

# FE can reach BE
docker exec -it frontend ping backend   # should succeed

# BE can reach DB
docker exec -it backend ping db         # should succeed
```

### Docker Compose

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    networks:
      - frontend_net
    environment:
      - VITE_API_URL=http://backend:3001

  backend:
    build: ./backend
    networks:
      - frontend_net    # reachable by FE
      - backend_net     # can reach DB
    environment:
      - DB_HOST=db
      - DB_PORT=5432

  db:
    image: postgres:15-alpine
    networks:
      - backend_net     # invisible to FE
    volumes:
      - db_data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: appdb

networks:
  frontend_net:
  backend_net:

volumes:
  db_data:
```

**What Compose automated vs CLI:**
- `docker network connect` for multi-network containers — Compose handles this declaratively
- Network naming with project prefix (`projectname_frontend_net`)

**What you learn:**
- A container can live on multiple networks simultaneously
- Network membership controls visibility — not just port exposure
- This is the foundation of zero-trust segmentation at compose level

---

## Phase 3 — Reverse Proxy (Nginx)

**Goal:** No container except nginx should bind to host ports. Nginx is the single public entry point.

```
[Internet :80] → [Nginx] → /        → [FE :3000]
                          → /api/   → [BE :3001]
```

### nginx/nginx.conf

```nginx
server {
  listen 80;

  location / {
    proxy_pass http://frontend:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }

  location /api/ {
    proxy_pass http://backend:3001/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```

### Raw Docker CLI

```bash
docker network create frontend_net
docker network create backend_net

# DB (backend_net only)
docker run -d --name db --network backend_net \
  -e POSTGRES_USER=user -e POSTGRES_PASSWORD=pass -e POSTGRES_DB=appdb \
  -v db_data:/var/lib/postgresql/data postgres:15-alpine

# Backend — both nets, NO host port binding
docker run -d --name backend --network frontend_net \
  -e DB_HOST=db app-backend
docker network connect backend_net backend

# Frontend — frontend_net only, NO host port binding
docker run -d --name frontend --network frontend_net \
  -e VITE_API_URL=http://backend:3001 app-frontend

# Nginx — only container with a host port
docker run -d --name nginx --network frontend_net \
  -p 80:80 \
  -v $(pwd)/nginx/nginx.conf:/etc/nginx/conf.d/default.conf \
  nginx:alpine
```

### Docker Compose

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"                        # ONLY nginx exposes a host port
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf
    networks:
      - frontend_net
    depends_on:
      - frontend
      - backend

  frontend:
    build: ./frontend
    # no ports: block — not directly accessible from host
    networks:
      - frontend_net

  backend:
    build: ./backend
    # no ports: block
    networks:
      - frontend_net
      - backend_net
    environment:
      - DB_HOST=db

  db:
    image: postgres:15-alpine
    networks:
      - backend_net
    volumes:
      - db_data:/var/lib/postgresql/data

networks:
  frontend_net:
  backend_net:

volumes:
  db_data:
```

**What you learn:**
- Removing `ports:` from a service doesn't stop containers from talking — only stops host access
- Nginx uses Docker DNS (`frontend`, `backend`) as upstream — same network required
- This is the correct prod exposure model: one ingress point, everything else internal

---

## Phase 4 — Dev vs Prod Split

**Goal:** Dev gets hot reload and verbose logs. Prod gets baked images and no source mounts.

### Raw Docker CLI

```bash
# Dev — bind mount source for hot reload
docker run -d --name backend \
  --network frontend_net \
  -e NODE_ENV=development \
  -e LOG_LEVEL=debug \
  -v $(pwd)/backend/src:/app/src \
  app-backend

# Prod — no mounts, code is baked into the image at build time
docker run -d --name backend \
  --network frontend_net \
  --restart unless-stopped \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  app-backend
```

### Docker Compose

**Base (`docker-compose.yml`) — shared config, no env-specific values:**
```yaml
services:
  frontend:
    build: ./frontend
    networks: [frontend_net]

  backend:
    build: ./backend
    networks: [frontend_net, backend_net]
    environment:
      - DB_HOST=db

  db:
    image: postgres:15-alpine
    networks: [backend_net]
    volumes:
      - db_data:/var/lib/postgresql/data

networks:
  frontend_net:
  backend_net:

volumes:
  db_data:
```

**Dev override (`docker-compose.override.yml`) — auto-loaded, no flag needed:**
```yaml
services:
  frontend:
    ports:
      - "3000:3000"
    volumes:
      - ./frontend/src:/app/src       # hot reload
    environment:
      - NODE_ENV=development

  backend:
    ports:
      - "3001:3001"                   # exposed for direct testing
    volumes:
      - ./backend/src:/app/src
    environment:
      - NODE_ENV=development
      - LOG_LEVEL=debug
```

**Prod override (`docker-compose.prod.yml`) — explicit flag required:**
```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf
    networks: [frontend_net]

  frontend:
    restart: always
    environment:
      - NODE_ENV=production

  backend:
    restart: always
    environment:
      - NODE_ENV=production
      - LOG_LEVEL=info
```

```bash
# Dev (override auto-applied)
docker compose up --build

# Prod
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build

# Debug merged config
docker compose config
docker compose -f docker-compose.yml -f docker-compose.prod.yml config
```

**What you learn:**
- `override.yml` merges automatically in dev — intentional behaviour, not a hack
- `docker compose config` shows the merged result — use it to debug overrides
- Bind mounts in prod are a mistake: source code should be baked into the image at build time

---

## Phase 5 — Reliability & Failure Simulation

**Goal:** `depends_on` is an ordering hint, not a readiness guarantee. Simulate crashes and observe restart behaviour.

### Raw Docker CLI

```bash
# Run DB with healthcheck
docker run -d --name db \
  --health-cmd="pg_isready -U user" \
  --health-interval=5s \
  --health-timeout=3s \
  --health-retries=5 \
  --health-start-period=10s \
  --network backend_net \
  -v db_data:/var/lib/postgresql/data \
  postgres:15-alpine

# Watch health status
docker inspect --format='{{.State.Health.Status}}' db
docker events --filter container=db    # live event stream

# Run backend with restart policy
docker run -d --name backend \
  --restart unless-stopped \
  --network frontend_net \
  -e DB_HOST=db \
  app-backend
docker network connect backend_net backend

# Simulate failures
docker stop db                         # kill DB — backend should log connection errors
docker start db                        # bring it back — watch backend reconnect
docker kill backend                    # kill backend — restart policy kicks in
docker ps                              # watch it come back
docker events                          # live event stream
```

### Docker Compose

```yaml
services:
  db:
    image: postgres:15-alpine
    networks: [backend_net]
    volumes:
      - db_data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: appdb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s              # grace period before checks begin

  backend:
    build: ./backend
    networks: [frontend_net, backend_net]
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy   # waits for healthcheck pass, not just container start

  frontend:
    build: ./frontend
    networks: [frontend_net]
    restart: unless-stopped
    depends_on:
      - backend

volumes:
  db_data:

networks:
  frontend_net:
  backend_net:
```

```bash
docker compose up -d

# Simulate failures
docker compose stop db
docker compose logs backend            # watch connection errors
docker compose start db
docker compose events                  # watch health transitions
docker compose kill backend
docker compose ps                      # watch restart
```

**Restart policy comparison:**
| Policy | Behaviour |
|--------|-----------|
| `no` | Never restarts (default) |
| `always` | Always restarts, including after `docker stop` |
| `unless-stopped` | Restarts on failure; respects manual `docker stop` |
| `on-failure[:N]` | Restarts only on non-zero exit; optional max retry count |

**What you learn:**
- `service_healthy` vs `service_started` — the difference is real
- App code still needs retry logic — healthcheck buys time, doesn't fix connection handling
- `docker compose events` is the underused debugging tool

---

## Phase 6 — Dockerfile Best Practices

These apply regardless of CLI or Compose — the Dockerfile is identical. Build invocation differs slightly.

### Build Caching — Layer Order

```dockerfile
# Bad — cache busted on every source code change
COPY . .
RUN npm install

# Good — deps cached unless package.json changes
COPY package*.json .
RUN npm install
COPY . .
```

**Test caching:**
```bash
docker build -t app-backend ./backend          # first build — slow
# change a .ts file, NOT package.json
docker build -t app-backend ./backend          # second build — npm install from cache
```

### Multi-Stage Build

```dockerfile
# ---- Stage 1: Build ----
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json .
RUN npm ci
COPY . .
RUN npm run build

# ---- Stage 2: Runtime ----
FROM node:20-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3001
USER node                          # non-root
CMD ["node", "dist/index.js"]
```

```bash
# Build specific stage (debug build stage without runtime)
docker build --target builder -t app-backend-debug ./backend

# Full build
docker build -t app-backend ./backend

# Check size diff
docker images | grep app-backend
```

### Image Size Targets
| Service | Base image | Target |
|---------|-----------|--------|
| FE (static + nginx) | `nginx:alpine` | < 30MB |
| BE (Node) | `node:20-alpine` | < 150MB |
| DB | `postgres:15-alpine` | ~80MB (official) |

### `.dockerignore`
```
node_modules
.git
*.log
.env
dist
coverage
.DS_Store
```

### Non-Root User
```dockerfile
# Alpine
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Node official images — built-in user
USER node
```

---

## Phase 7 — Storage: Volumes

### Raw Docker CLI

```bash
# Create named volumes explicitly
docker volume create db_data
docker volume create uploads

# Mount named volume for DB
docker run -d --name db \
  -v db_data:/var/lib/postgresql/data \
  postgres:15-alpine

# Mount uploads volume into backend
docker run -d --name backend \
  -v uploads:/app/uploads \
  app-backend

# Dev bind mount (source code hot reload)
docker run -d --name backend \
  -v $(pwd)/backend/src:/app/src \
  app-backend

# Inspect and manage
docker volume inspect db_data
docker volume ls
docker volume prune              # remove unused named volumes
```

### Docker Compose

```yaml
services:
  backend:
    build: ./backend
    volumes:
      - uploads:/app/uploads           # named volume — persists across restarts

  db:
    image: postgres:15-alpine
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql   # seed on first run

volumes:
  db_data:
  uploads:
```

**Volume type comparison:**
| Type | Syntax | Use case |
|------|--------|----------|
| Named volume | `db_data:/var/lib/postgresql/data` | DB persistence, uploads |
| Bind mount | `./src:/app/src` | Dev hot reload only |
| Anonymous volume | `/app/node_modules` | Isolate container path from host |

**What you learn:**
- `docker compose down` preserves named volumes; `docker compose down -v` destroys them
- Uploads volume survives container replacement — the container is ephemeral, the data isn't
- Bind mounts in prod = portability and security risk

---

## Phase 8 — Logging

### Raw Docker CLI

```bash
# View logs
docker logs backend
docker logs -f backend                  # follow
docker logs --tail=50 backend           # last 50 lines
docker logs --since=30m backend         # last 30 minutes

# Set log driver and rotation at run time
docker run -d --name backend \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  app-backend

# View log files on host (Linux)
# /var/lib/docker/containers/<id>/<id>-json.log
```

### Docker Compose

```yaml
services:
  backend:
    build: ./backend
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  frontend:
    build: ./frontend
    logging:
      driver: json-file
      options:
        max-size: "5m"
        max-file: "2"
```

```bash
docker compose logs -f                   # all services combined
docker compose logs -f backend           # single service
docker compose logs --tail=100 backend
docker compose logs --since=1h
```

**Structured logging (app-side):**
```json
{"level":"info","msg":"POST /upload","service":"backend","status":200,"ms":34}
```

```bash
# Filter with jq
docker logs backend 2>&1 | jq 'select(.level == "error")'
```

**What you learn:**
- Log rotation (`max-size`, `max-file`) prevents disk fill on dev machines
- Combined `docker compose logs` simulates what a log aggregator sees
- App-level JSON logging > relying on Docker log format parsing

---

## Phase 9 — Docker Hub & Image Distribution

### Build, Tag, Push

```bash
# Login
docker login

# Build with proper tag
docker build -t yourusername/app-backend:v1.0.0 ./backend
docker build -t yourusername/app-backend:latest ./backend

# Push both tags
docker push yourusername/app-backend:v1.0.0
docker push yourusername/app-backend:latest

# Simulate CI tagging with git SHA
docker build -t yourusername/app-backend:$(git rev-parse --short HEAD) ./backend
docker push yourusername/app-backend:$(git rev-parse --short HEAD)
```

### Pull and Use in Compose

```yaml
# Use pre-built image from Hub instead of local build
services:
  backend:
    image: yourusername/app-backend:v1.0.0    # pull from Hub
    # build: ./backend                        # commented out
```

```bash
# Pull explicitly
docker pull yourusername/app-backend:v1.0.0

# Pull and run directly via CLI
docker run -d --name backend \
  --network frontend_net \
  yourusername/app-backend:v1.0.0
```

### Private Repo

```bash
# Push to private repo (create it first on Docker Hub UI)
docker login
docker push yourusername/private-backend:v1.0.0

# Pull on another machine — must login first
docker login
docker pull yourusername/private-backend:v1.0.0
```

**Tagging strategy:**
| Tag | Use |
|-----|-----|
| `:latest` | Always points to most recent — convenient, dangerous in prod |
| `:v1.2.3` | Semver — use in prod deployments |
| `:abc1234` | Git SHA — immutable, traceable to exact commit |

**What you learn:**
- `:latest` is a moving target — pin versions in prod
- Private repo auth required for pull on any machine
- Git SHA tagging mirrors what real CI pipelines produce

---

## Phase 10 — Security & Scanning

### Scan Images

```bash
# Docker Scout (built into Docker Desktop/CLI)
docker scout cves yourusername/app-backend:latest
docker scout recommendations yourusername/app-backend:latest

# Trivy (better coverage, free, install separately)
trivy image yourusername/app-backend:latest
trivy image --severity HIGH,CRITICAL yourusername/app-backend:latest

# Scan filesystem before building
trivy fs ./backend
```

### Secrets — Never in Image

```dockerfile
# BAD — baked into image layer, visible in docker history
ENV DB_PASSWORD=supersecret

# GOOD — pass at runtime
```

```bash
# .env — never committed to git
DB_PASSWORD=supersecret
JWT_SECRET=changeme
```

```yaml
# Compose — reads from .env automatically
services:
  backend:
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
      - JWT_SECRET=${JWT_SECRET}
```

```bash
# CLI equivalent
docker run -d --name backend \
  -e DB_PASSWORD=${DB_PASSWORD} \
  -e JWT_SECRET=${JWT_SECRET} \
  app-backend
```

**.dockerignore (security-critical):**
```
.env
.env.*
*.pem
*.key
secrets/
```

**Security checklist:**
- [ ] Non-root user in Dockerfile
- [ ] `.dockerignore` excludes all secrets and credentials
- [ ] No hardcoded secrets in Dockerfile or compose file
- [ ] Slim/alpine base images
- [ ] Scan before every push

**What you learn:**
- `ENV` in Dockerfile bakes the value into an image layer — visible via `docker history`
- Runtime env vars (`-e` or `environment:`) are safer — not stored in image
- Scanning is a habit, not a one-time act — rescan after base image updates

---

## Phase 11 — Resource Limits

### Raw Docker CLI

```bash
# Memory + CPU limits
docker run -d --name backend \
  --memory="512m" \
  --cpus="0.5" \
  app-backend

# Verify limits
docker inspect backend | grep -A5 -i "memory\|cpu"

# Live usage
docker stats
docker stats backend
```

### Docker Compose

```yaml
services:
  backend:
    build: ./backend
    mem_limit: 512m
    cpus: 0.5

  frontend:
    build: ./frontend
    mem_limit: 256m
    cpus: 0.25

  db:
    image: postgres:15-alpine
    mem_limit: 512m
    cpus: 0.5
```

> `deploy.resources` syntax requires Swarm mode. For standalone Compose V2, use `mem_limit` and `cpus` directly at the service level.

**What you learn:**
- Unconstrained containers will consume all available host memory — matters on shared dev servers
- `docker stats` is your live resource monitor
- Limits simulate realistic prod constraints locally

---

## Phase 12 — Productivity Commands Reference

```bash
# ── Images ──────────────────────────────────────────────────
docker images                           # list all
docker images -a                        # including intermediate layers
docker rmi <image>                      # remove image
docker image prune                      # remove dangling (untagged)
docker image prune -a                   # remove all unused
docker history <image>                  # see layer breakdown + sizes

# ── Containers ──────────────────────────────────────────────
docker ps                               # running
docker ps -a                            # all including stopped
docker start / stop / restart <name>
docker rm <container>                   # remove stopped container
docker rm -f <container>                # force remove running container

# ── Inspect & Debug ─────────────────────────────────────────
docker inspect <container>              # full metadata JSON
docker exec -it <container> sh          # shell into running container
docker exec -it <container> env         # check env vars
docker top <container>                  # processes inside container
docker stats                            # live CPU/mem for all containers
docker stats <container>                # single container

# ── Networks ────────────────────────────────────────────────
docker network ls
docker network inspect <network>
docker network connect <network> <container>
docker network disconnect <network> <container>
docker network prune                    # remove unused networks

# ── Volumes ─────────────────────────────────────────────────
docker volume ls
docker volume inspect <volume>
docker volume prune                     # remove unused named volumes

# ── Compose ─────────────────────────────────────────────────
docker compose up --build               # build + start
docker compose up -d                    # detached
docker compose down                     # stop + remove containers + networks
docker compose down -v                  # also remove volumes
docker compose ps                       # service status
docker compose logs -f                  # follow all logs
docker compose logs -f <service>        # single service
docker compose exec <service> sh        # shell into service
docker compose config                   # show merged compose config (debug overrides)
docker compose events                   # live event stream

# ── Cleanup ─────────────────────────────────────────────────
docker system prune                     # stopped containers + dangling images + unused networks
docker system prune -a                  # + all unused images
docker system prune -a --volumes        # nuclear — everything unused including volumes
docker system df                        # disk usage breakdown
```

---

## Scenarios Quick Reference

| Phase | Scenario | Raw Docker | Compose |
|-------|----------|------------|---------|
| 1A | Host localhost / VPS style — all ports exposed, no Docker network isolation | `-p` on all containers, `host-gateway` for container→host | `-p` on all services incl. DB, `localhost` in env vars |
| 1B | Docker network style — internal DNS, DB off host | `docker network create` + `docker run`, no `-p` on DB | default network, service name DNS, no `ports:` on DB |
| 2 | Multi-network isolation | `docker network connect` for multi-net | `networks:` per service |
| 3 | Nginx reverse proxy | manual nginx run, no `ports` on FE/BE | nginx service, no `ports:` on others |
| 4 | Dev vs prod split | separate `docker run` commands per env | `override.yml` + `prod.yml` |
| 5 | Healthchecks + restart | `--health-*` flags + `--restart` | `healthcheck:` + `restart:` + `condition: service_healthy` |
| 6 | Dockerfile best practices | `docker build --target` for stage testing | same Dockerfile, `build:` key |
| 7 | Volumes (named + bind) | `docker volume create` + `-v` flags | `volumes:` top-level declaration |
| 8 | Logging | `--log-driver` flags + `docker logs` | `logging:` per service |
| 9 | Docker Hub | `docker build / push / pull` + tagging | `image:` key for pre-built images |
| 10 | Security + scanning | `trivy image`, runtime `-e` for secrets | `.env` + `${VAR}` in `environment:` |
| 11 | Resource limits | `--memory` + `--cpus` | `mem_limit` + `cpus` at service level |
| 12 | Productivity | full CLI reference | `docker compose` equivalents |

---

## What's Explicitly Out of Scope (Next Layer)

| Topic | Why It Matters |
|-------|---------------|
| Kubernetes | Same concepts — pods, services, volumes — orchestrated at scale |
| Docker Swarm | Compose-native clustering, lighter than K8s |
| Secrets management | Docker secrets / Vault — prod-grade credential handling beyond `.env` |
| TLS/HTTPS | Certbot + nginx for real HTTPS termination |
| CI/CD integration | GitHub Actions → build → scan → push to Hub → deploy |
| Observability | Prometheus + Grafana (metrics), Loki (logs), Jaeger (traces) |

---

> These aren't gaps in the labs — they're the next tier. The 12 phases above build a solid production-grade container baseline. Everything beyond this is orchestration and platform engineering territory.