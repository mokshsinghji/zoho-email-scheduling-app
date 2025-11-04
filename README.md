# Zoho Email Scheduling App

A minimal Go HTTP server that lays the groundwork for a Zoho email scheduling integration. The project ships with a tiny `net/http` application that exposes a welcome page and a JSON health check, providing a simple starting point for future scheduling logic or webhook handling.

## Features

- Lightweight Go web server with no external dependencies
- Friendly home page served at the root path (`/`)
- JSON health check endpoint suitable for uptime monitoring (`/health`)
- Ready-to-extend structure for adding Zoho-specific scheduling workflows

## Project Structure

```
.
├── go.mod      # Module definition
├── main.go     # Application entry point and HTTP handlers
└── README.md   # Project documentation (this file)
```

## Prerequisites

- Go 1.21 or newer (any toolchain capable of building Go modules)

## Getting Started

Install dependencies (there are none beyond the Go standard library) and run the server directly:

```bash
# Run without building a binary
go run ./...
```

To build a standalone binary:

```bash
go build -o zoho-email-scheduling-app
./zoho-email-scheduling-app
```

By default, the server listens on port `8080`.

## API Endpoints

| Method | Path    | Description                               |
|--------|---------|-------------------------------------------|
| GET    | `/`     | Returns a welcome message for the service |
| GET    | `/health` | Returns `{ "status": "healthy" }` to signal readiness |

### Example Requests

```bash
# Home endpoint
curl http://localhost:8080/

# Health check endpoint
curl http://localhost:8080/health
```

## Extending the Server

The current implementation is intentionally small. To integrate with Zoho or implement actual scheduling logic, add new handlers inside `main.go` (or refactor into additional packages) and wire them up with the standard Go HTTP router.

---

Feel free to fork the repository and adapt it to match your own scheduling workflows or deployment environment.
