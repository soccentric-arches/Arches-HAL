# Arches-HAL

C++17 hardware abstraction and test library for NVIDIA Jetson (Tegra).

Arches-HAL has one module per hardware area, such as GPIO, storage or cameras. Each module reads the Linux device files and system interfaces, runs a set of checks and returns results in one common format. Arches-Client links the library to test a device. The repository also holds the Protocol Buffer and gRPC definitions that Arches-Server and Arches-PySDK use.

## Features

- 51 hardware modules, each built as its own library and with its own test program
- One combined library (`acu_full_test`), static and shared
- Four run modes: once, for a fixed time, continuously, or until a condition is met
- 51 module message definitions and two gRPC services in `protos/`
- Message format and settings for an STM32 companion controller over UART, SPI or USB
- Optional alarm reports to Arches-Instrumentation, included only when its package is found at build time
- DEB and IPK packages (and RPM)

## Status

No test result from a physical board is recorded in this repository. A successful build does not show that a peripheral works. Device paths, drivers and wiring need checking on your own board.

Known gaps:

- **Test programs return success even when a check fails**, unless you add `--strict`. `make test` does not add it, so read the result tables.
- **The STM32 link does not talk to the controller yet.** `Stm32Transport::roundTrip` builds the reply on the host, even with mock mode off. A PASS there only checks the message format.
- **`make lint` fails**, because the build image does not contain cppcheck.
- **Packages are incomplete.** They leave out `libhal_protos_shared.so`. The meta-arches recipe copies it separately.
- **Some checks come from other boards.** For example, a few look for Hailo accelerators or Raspberry Pi add-on boards.

## Supported hardware

NVIDIA Jetson boards with L4T (JetPack). Device paths and limits are in `src/platform_arches.h`. `src/platform_rpi5.h` only keeps older names that some modules still use; it holds Jetson values.

## Modules

| Area | Modules |
|---|---|
| Compute and media | `cpu`, `gpu`, `system_memory`, `deep_learning_accelerator`, `vision_accelerator`, `video_encode_decode` |
| Camera, display and audio | `camera_interfaces`, `camera_module3`, `mipi_csi`, `display_interfaces`, `mipi_dsi`, `audio_interfaces` |
| Buses and I/O | `gpio`, `i2c`, `spi`, `uart`, `rs485`, `can_bus`, `pwm_output`, `analog_input`, `communication_interface`, `external_connector`, `serializer_deserializer`, `mcu_interface` |
| Network | `ethernet`, `ethernet_switch`, `bluetooth` |
| Storage and expansion | `storage`, `emmc`, `nvme`, `sd_card`, `usb`, `pcie` |
| Sensors | `environmental`, `imu`, `accelerometer`, `gnss`, `sense_hat` |
| Power, heat and time | `power_management`, `battery`, `poe_hat`, `thermal_management`, `clock_and_timing`, `rtc` |
| Safety and system | `watchdog_and_reset`, `functional_safety`, `reliability`, `security_features`, `system_integration`, `software_interface`, `debug_and_development_interfaces` |

Sources are in `src/`, and each module's program is named `test_<module>`, for example `test_gpio`.

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make and Git
- Network access for the first build, which creates the build image

```bash
git clone https://github.com/soccentric-arches/Arches-HAL.git
cd Arches-HAL
make setup    # check Docker, add buildx and ARM64 emulation
make build    # build everything in Docker
make list     # list the built programs
```

Everything is built for 64-bit ARM. On an x86 host this uses emulation, so it is slow. The programs need system libraries at least as new as those in Ubuntu 22.04. Libraries are written to `build/cross/lib/` and programs to `build/cross/bin/`.

## On a device

There is no deploy target. Copy the programs you need from `build/cross/bin/`, or use an image built with meta-arches, which installs them:

```bash
scp build/cross/bin/test_gpio <user>@<device-ip>:/tmp/
ssh <user>@<device-ip> /tmp/test_gpio --strict
```

Module test programs accept these arguments:

| Arguments | What it does |
|---|---|
| none, or `one-shot` | Run every check once |
| `monitoring [interval_ms]` | Repeat until Ctrl+C |
| `long-term <interval_ms> <duration>` | Repeat for a fixed time, such as `30s` or `2h` |
| `monitor-test <interval_ms> <duration>` | The same, with temperature, clock and memory readings |
| `event <poll_ms> <criteria> [max_duration]` | Report when a condition is met, such as `any-fail` |

The watchdog test opens `/dev/watchdog0`, which can start the watchdog and restart the device. Do not run it on a system you cannot interrupt.

## Use the library

Check out Arches-HAL next to your project and add it with CMake, as Arches-Client does:

```cmake
find_package(Threads REQUIRED)
add_subdirectory(../Arches-HAL hal_build EXCLUDE_FROM_ALL)
target_link_libraries(my_app PRIVATE acu_full_test)
```

Each module has a class, such as `GpioTesting` in `gpio_lib/gpio_lib.h`. Create one and call `runTests(TestMode::SINGLE_SHOT, callback)`; the callback receives the list of results.

### Packages

`make docker-package` writes `arches-hal_1.0_arm64.deb` and a matching `.ipk` to `build/cross/`. The IPK file is the same package under another name. `make docker-package-rpm` builds an RPM. Packages contain the libraries, headers and test programs. They do not list gRPC and Protocol Buffers as dependencies, so install those yourself.

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Check Docker, add buildx and ARM64 emulation |
| `make build` | Build in Docker |
| `make test` | Build and run all tests in Docker |
| `make list` | List the built programs |
| `make docker-package` | Build the DEB and IPK packages |
| `make docker-package-rpm` | Build the RPM package |
| `make format` | Format the code with clang-format |
| `make doc` | Build the API reference in `build/cross/docs/` |
| `make ci` | Run the pipeline stages from `.basecamp.yml` |
| `make clean` | Remove `build/` |
| `make help` | List every target |

Run `make build` once before `make format` or `make doc`.

If you change `docker/Dockerfile`, run `make -C docker build`. The other targets reuse an existing image.

## Testing

```bash
make test
```

This runs every test program with CTest under ARM64 emulation. Most modules need real hardware, so their results only count on a device.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Modules, shared base classes and platform constants |
| `protos/` | Message and service definitions, module list |
| `tests/` | One test program per module, and tests for shared code |
| `docker/` | Build image |
| `cmake/` | Packaging helpers |
| `script/` | Host tool installer and target runner |

`build/` is created by the build and is not committed.

## How it fits

![How Arches-HAL fits in](docs/diagrams/system.drawio.svg)

- [Arches-Client](https://github.com/soccentric-arches/Arches-Client) links the library and runs the modules on the device.
- [Arches-Server](https://github.com/soccentric-arches/Arches-Server) builds against the generated message and service libraries.
- [Arches-PySDK](https://github.com/soccentric-arches/Arches-PySDK) generates its Python bindings from `protos/`.
- [meta-arches](https://github.com/soccentric-arches/meta-arches) builds the library into the device image.
- [Arches-Instrumentation](https://github.com/soccentric-arches/Arches-Instrumentation) receives alarms over a Unix socket, when enabled.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview and earlier notes](docs/overview.md); parts are out of date
- [Interface definitions, and how to add a module](protos/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
