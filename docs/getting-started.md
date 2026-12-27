# Getting started with Arches-HAL

## Prerequisites

- Make and Docker, usable without sudo. `make setup` prepares the host.
- Target hardware for tests that touch devices.

## Build

```sh
make setup
make build     # ARM64 cross-build in Docker
```

## Run

Not applicable: this is a library. The built test applications are listed by `make list`.

## Test

```sh
make test      # CTest in Docker under QEMU
make lint      # cppcheck
```

## Troubleshooting

- The STM32 transport runs in mock mode unless `ARCHES_STM32_MOCK` is set to a false value.
- A compiled test binary does not mean it passed on target hardware.
