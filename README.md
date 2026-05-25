# Marshal

Distributed Android device management platform for Kubernetes clusters. Marshal orchestrates physical Android devices attached to cluster nodes, making them remotely accessible via VNC and RTMP streaming, with a web dashboard for real-time inspection and an MCP server for AI agent integration.

## Architecture

```
                            ┌─────────────┐
                            │  MCP Server │
                            │ (AI agents) │
                            └──────┬──────┘
                                   │ HTTP
                                   ▼
┌───────────┐     ┌──────────────────────┐     ┌─────────────────┐
│ Dashboard │────▶│    Services API      │────▶│   PostgreSQL    │
│ (Next.js) │     │  /api/v1/devices     │     │  schema:marshal │
└─────┬─────┘     └──────────────────────┘     └─────────────────┘
      │                    │
      │ WebSocket          │ shared Python package
      │ (proxied)          │
      ▼                    ▼
┌───────────┐     ┌──────────────────────┐
│ Dashboard │     │    Services Edge     │
│ Middleware│────▶│  (WebSocket proxy)   │
└───────────┘     └──────────┬───────────┘
                             │
                             │ ws://{pod}.{ns}:6080
                             ▼
                    ┌─────────────────┐
                    │   Device Pod    │
                    │ scrcpy+VNC+RTMP │
                    └────────┬────────┘
                             │ ADB
                    ┌────────┴────────┐
                    │  ADB Server Pod │
                    │ (K8s orchestr.) │
                    └─────────────────┘
```

## Components

### adbserver

Runs on Kubernetes nodes with USB-attached Android devices. On startup it discovers connected devices via ADB, registers them in the database, and creates a Kubernetes Deployment for each device (using the `marshal-device` image). It also exposes a NodePort service mapping ADB port 5037 so other pods can reach the ADB server.

- **Language:** Python 3.12 (FastAPI)
- **Internal packages:** `packages/k8s` — Kubernetes deployment/service management (`K8sJobManager`, `ADBServerService`)
- **Ports:** 8000 (API), 5037 (ADB)

### device

Per-device runtime pod deployed by adbserver for each connected Android device. Sets up a complete screen mirroring pipeline: scrcpy captures the device screen onto a virtual X display, x11vnc serves it over VNC, websockify provides a WebSocket bridge (noVNC) on port 6080, and ffmpeg streams the screen via RTMP.

- **Language:** Python 3.12 (FastAPI, health check only)
- **Stack:** scrcpy + Xvfb + x11vnc + websockify + ffmpeg
- **Ports:** 6080 (noVNC), RTMP stream

### database

Shared data layer for all components. Ships as a dual package: a Python package (`marshal-database`) providing SQLAlchemy models, Pydantic schemas, and session utilities used by the backend services, and a JavaScript package using Prisma for database migrations.

- **Language:** Python (SQLAlchemy ORM) + JavaScript/TypeScript (Prisma migrations)
- **Database:** PostgreSQL with `marshal` schema
- **Key model:** `Device` — id, serial, name, description, status, metadata (JSONB), soft-delete timestamps

### services

Two FastAPI applications sharing a common data-access package:

- **API** (port 8000) — REST API for device CRUD. The dashboard and MCP server talk to this.
  - `GET /v1/devices` — list devices (paginated)
  - `GET /v1/devices/{id}` — get a device
  - `PATCH /v1/devices/{id}` — update device name/description
- **Edge** (port 8001) — WebSocket proxy that bridges the dashboard's VNC connection to the device pod's websockify endpoint inside the Kubernetes cluster.

- **Language:** Python 3.12 (FastAPI)
- **Internal packages:** `packages/data` — `DeviceDataService` data-access layer

### dashboard

Web UI for browsing and inspecting devices. Displays devices as a card grid; clicking "Inspect" opens a dialog with device details and a live VNC stream. Next.js middleware proxies `/api/*` to the services API and `/websockify` to the Edge WebSocket proxy.

- **Language:** TypeScript / React
- **Framework:** Next.js 16 (App Router)
- **UI:** shadcn/ui + Tailwind CSS v4 + lucide-react
- **State:** Valtio
- **Internal packages:** `packages/api` (axios client), `packages/schemas` (Zod), `packages/services` (state management)

### mcp

MCP (Model Context Protocol) server that exposes device management as AI agent tools over SSE transport. Allows AI agents to discover, assign, and release devices, as well as install applications.

- **Language:** Python 3.12 (FastMCP)
- **Tools:** `get_devices`, `get_device`, `assign_device`, `release_device`, APK installation
- **Port:** 8000 (SSE)

## Repositories

- [marshal-adbserver](https://github.com/f20i/marshal-adbserver) ADB server + K8s device orchestrator
- [marshal-dashboard](https://github.com/f20i/marshal-dashboard) Next.js web UI
- [marshal-database](https://github.com/f20i/marshal-database) Shared database layer (Python + JS)
- [marshal-device](https://github.com/f20i/marshal-device) Per-device runtime pod
- [marshal-mcp]() MCP server for AI agents
- [marshal-services](https://github.com/f20i/marshal-services) API server + Edge WebSocket proxy
