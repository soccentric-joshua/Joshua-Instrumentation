# Getting started with Joshua-Instrumentation

## Prerequisites

- Docker and GNU Make (the Makefile default).
- Or `BUILD_IN_DOCKER=0` with a C++17 toolchain, CMake and protoc/gRPC.

## Build

```bash
make build     # preset host-debug
make build PRESET=host-release
```

## Run

Not applicable: there is no run target. The daemons start on the device from the units in `system/`.

## Test

```bash
make test
make check-format
make tidy
```

## Troubleshooting

- [overview.md](overview.md) says there is no container build; the Makefile builds in Docker unless `BUILD_IN_DOCKER=0`.
