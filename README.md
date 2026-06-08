# XDN Prototype

A prototype distributed node system in Go:
- **3 Docker containers** (`myapp:latest`) each with its own bind-mounted volume
- **3 HTTP proxy listeners** — reads go to whichever node the client hits; writes (`POST`, `PUT`, `PATCH`, `DELETE`) are always routed to the primary
- **`fuselog_core`** watches the primary's volume for filesystem changes and emits state diffs
- **`fuselog_apply` (×2)** applies those diffs to each backup volume in real time

```
Client → :8081 (primary)  →  xdn-primary  [reads + writes]
Client → :8082 (backup1)  →  xdn-backup1  [reads] / xdn-primary [writes]
Client → :8083 (backup2)  →  xdn-backup2  [reads] / xdn-primary [writes]

./volumes/primary/  ←──── fuselog_core ────→  ./volumes/diffs/
                                                    │
                              ┌─────────────────────┤
                              │                     │
                         fuselog_apply         fuselog_apply
                              │                     │
                    ./volumes/backup1/    ./volumes/backup2/
```

## Prerequisites

- Go 1.22+
- Docker daemon running locally
- `fuselog_core` and `fuselog_apply` binaries built and placed in the project root (or update paths in `config.go`)

## Setup

```bash
# 1. Download dependencies
go mod tidy

# 2. (Optional) Edit config.go to set your image name, ports, binary paths, etc.

# 3. Run
go run .
```

## Configuration

All settings are in `config.go → DefaultConfig()`:

| Field | Default | Description |
|---|---|---|
| `Image` | `myapp:latest` | Docker image for all three containers |
| `AppPort` | `8080` | Port the app listens on inside the container |
| `PrimaryPort` | `8081` | External proxy port for the primary node |
| `Backup1Port` | `8082` | External proxy port for backup 1 |
| `Backup2Port` | `8083` | External proxy port for backup 2 |
| `VolumeBase` | `./volumes` | Base dir; subdirs are created automatically |
| `DiffDir` | `./volumes/diffs` | Where fuselog_core writes state diffs |
| `FuselogCore` | `./fuselog_core` | Path to the fuselog_core binary |
| `FuselogApply` | `./fuselog_apply` | Path to the fuselog_apply binary |

## fuselog binary interface

The Go program invokes the binaries as:

```
fuselog_core  <watch_dir>  <diff_output_dir>
fuselog_apply <diff_dir>   <apply_target_dir>
```

Adjust the `exec.Command` calls in `internal/fuselog/watcher.go` if your binaries use a different argument order or flags.

## Shutdown

`Ctrl+C` (or `SIGTERM`) triggers a clean shutdown:
1. HTTP proxies stop accepting connections
2. fuselog processes receive SIGINT
3. Docker containers are stopped and removed
