# Arches-HAL

## Overview

Arches-HAL is the C++17 hardware abstraction and validation library for Arches, with the shared Protobuf/gRPC definitions in `protos/`. It targets NVIDIA Jetson (with an STM32 transport) and also has Raspberry Pi 5 bindings.

## How it fits

![How Arches-HAL fits in](docs/diagrams/system.drawio.svg)

Arches-Client and Arches-Server build against Arches-HAL, and Arches-PySDK generates its bindings from `protos/`. It reports to Arches-Instrumentation over a Unix socket, and meta-arches packages it into the OS image.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
