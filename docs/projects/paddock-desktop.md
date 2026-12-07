# Paddock desktop app

## Goal

The desktop app, now named Mullet Earth, is one file an operator downloads and runs: an AppImage or a `.deb` on Linux. Starting it opens a window with the Fly page, and the fleet appears in it. The operator needs no browser, no Docker, no ROS 2 install, no clone of `mullet-interfaces` and no `make dev`.

The app still draws its UI with web technology, inside its own window. The operator's workflow and the safety boundary do not change, and the Fly page is the only page in version 1. What goes away is the setup around them. Today the gateway needs ROS 2 Jazzy, so it runs in a Docker image built on the laptop, and the UI runs in a separate Vite server that the operator opens in a browser.

### Status: under way as Mullet Earth

The project started on 2026-12-07, and its milestone 1 (the spike) is done with a go. The decisions taken that day replace some of what this brief first proposed. The sections below follow the decisions where the two differ; [Milestone 1 results](#milestone-1-results) holds the measurements.

| Decision | Was in this brief | Now |
| --- | --- | --- |
| Name and repository | the Paddock desktop app, inside mullet-paddock | Mullet Earth, in the new private repository `skymule-ai/mullet-earth`. It is rebuilt from scratch and copies Paddock's mechanisms. The operator UI stays basically the same. mullet-paddock stays in use and later becomes the portable (web) version of Earth |
| Names on disk | binary `paddock`, settings in `~/.config/mullet-paddock` | window "Mullet Earth", binary `mullet-earth`, settings in `~/.config/mullet-earth` |
| Scope of version 1 | the Fly and Plan pages, mission load, tile prefetch | the Fly page only: fleet map, takeoff, hold, return home, land, event log. Mission frameworks, the Plan page, **Start mission** and tile prefetch return with [mission packs](mission-packs.md). The **Record** button stays, disabled |
| Platforms | Linux, and maybe Windows and macOS | Linux only: an AppImage (any x86_64 distribution with glibc 2.35 or newer) and a `.deb` (uses the system WebKitGTK) |
| Release builds | the oldest Ubuntu we support | in an `ubuntu:22.04` Docker image, also in CI. The app itself never runs in Docker |
| Distribution | CI attaches artifacts to a GitHub Release, with an optional in-app updater | a private repository, manual download, no in-app updater |
| LAN access | `--serve` listens on the LAN, with a token as an open question | the core listens on `127.0.0.1` only, and there is no `--serve` in version 1. Every `/api` and `/ws` call needs a per-launch session cookie, and the core checks `Host` and `Origin` |
| ROS 2 link | `ros2-client` 0.10; Zenoh as an open question | `ros2-client` 0.12.1 (October 2026), which has a DDS and a Zenoh backend behind Cargo features. DDS is used now; Zenoh is a feature switch if the fleet moves to `rmw_zenoh` |
| Settings | domain, interface and unicast peers, in a file under `~/.config` | one file in the user's config directory. The interface setting is possible; the unicast peers setting is not, because RustDDS has no peer list |
| Quality bar | not stated | strict lints, typed errors, full test ports, golden-JSON contract tests between Rust and TypeScript, CI gates, and one reviewed pull request per milestone |

## Fits into the stack as

A new repository, [mullet-earth](https://github.com/skymule-ai/mullet-earth), that replaces the browser, Docker and Python parts of [mullet-paddock](../stack/paddock.md) with a native window and a Rust core. It copies Paddock's mechanisms and the operator UI, and keeps the drone-facing API contract.

### What changes and what stays

| Part | Today | Desktop app |
| --- | --- | --- |
| Operator UI | React, Vite, MapLibre, in a browser tab | the Fly page, rebuilt in the new repository with the same operator UI, in a native window |
| Gateway | FastAPI and rclpy, 2.2k lines of Python, in a Docker image with ROS 2 Jazzy | a Rust core, in the same process as the window |
| ROS 2 link | rclpy over Fast DDS | `ros2-client` 0.12.1 over RustDDS: pure Rust, no ROS install |
| `mullet_interfaces` types | built from a clone vendored at `gateway/vendor/` | generated at compile time from the same `.msg`, `.srv` and `.action` files |
| Configuration | `.env.ros2`, `MULLET_*` variables, `gateway.yaml` | a settings panel, stored in `~/.config/mullet-earth`; `gateway.yaml` stays as the source of the defaults |
| Tile cache | `~/.cache/mullet-tiles` on the host, `.tile-cache/` in Docker | `~/.cache/mullet-tiles`, as on the host today |
| Start | `make dev`, or `make ros2-dev` and `make frontend-dev` | double-click, or `mullet-earth` in a terminal |
| Serving a tablet on the field network | the Vite dev server | not in version 1: the core listens on `127.0.0.1` only |

### Architecture

```mermaid
flowchart LR
    subgraph today["Today"]
        B["Browser"] -->|"HTTP, WS :8000"| G["FastAPI gateway<br/>Python, rclpy<br/>Docker, ROS 2 Jazzy"]
        V["Vite :5173"] -->|UI bundle| B
    end
    subgraph desktop["Desktop app: one process"]
        W["Tauri window<br/>same React build"] -->|"HTTP, WS on 127.0.0.1"| R["Rust core<br/>axum, tokio"]
        R --> N["ros2-client<br/>RustDDS"]
        R --> T["tile cache"]
    end
    G -->|"DDS, domain 0"| D["Drones<br/>mullet_core, frameworks"]
    N -->|"DDS, domain 0"| D
```

The Rust core serves today's REST and WebSocket API, and also serves the built frontend. The window opens `http://127.0.0.1:<port>/`, so the UI and the API share one origin. This has three consequences:

- The frontend does not change. `api/client.ts` falls back to `window.location.origin` when `VITE_GATEWAY_URL` is not set, which is a one-line change. The Vite dev server keeps working for development.
- The window needs no Tauri IPC at all. Settings are API endpoints like the rest.
- The live SITL test (`gateway/tests/test_sitl_live.py`) speaks HTTP, so it runs against the Rust core unchanged.

The core listens on `127.0.0.1` only, and version 1 has no `--serve` mode, because the API can command the fleet. Every `/api` and `/ws` call needs a session cookie that the core creates at each launch, and the core checks the `Host` and `Origin` headers.

### Why Rust: the ROS 2 problem

The hard part is not the window: Tauri, Electron and a native toolkit can all show one. It is the ROS 2 link. rclpy and rclcpp link against `rcl` and a DDS vendor library, so they need ROS 2 installed or bundled. A pure-Rust implementation of DDS and of the ROS 2 conventions on top of it does not. It compiles into the binary like any other crate, and that is what makes "download and run" possible.

[`ros2-client`](https://github.com/jhelovuo/ros2-client) (by Atostek, on [RustDDS](https://github.com/jhelovuo/RustDDS)) is that implementation. It links to no rcl, rclcpp or non-Rust DDS library. Version 0.12.1 (October 2026) targets Jazzy and publishes interoperability tests, and it has a DDS and a Zenoh backend behind Cargo features. It implements publishers, subscriptions, service clients, and an action client built from the goal, cancel and result services and the feedback and status topics, which is how ROS 2 actions work on the wire. The gateway needs nothing else.

### Options

| Option | UI | ROS 2 link | Runs with nothing installed | Reuses today's code | Verdict |
| --- | --- | --- | --- | --- | --- |
| **Tauri 2 + Rust core** | today's React build | `ros2-client` | yes | the operator UI and the gateway's mechanisms, copied into a new repository | **chosen**; milestone 1 passed |
| Tauri 2 + Python gateway as a sidecar | today's React build | rclpy, in a ROS environment packed with pixi | yes, at about 1 GB | everything | not needed in SITL; real drones are checked in milestone 6 |
| Electron + Rust core | today's React build, in bundled Chromium | `ros2-client` | yes, at about 150 MB more | everything | not needed: milestone 1 found MapLibre smooth in WebKitGTK |
| Native Rust UI (egui, iced, Slint) | rewritten | `ros2-client` | yes | none | no: no Rust map library matches MapLibre's 3D terrain, extrusions and vector tiles, and [Mission packs](mission-packs.md) need a JavaScript host |
| Qt/QML, like QGroundControl | rewritten | rclcpp | only by bundling ROS | none | no |

Tauri uses the system webview: WebKitGTK on Linux, WebView2 on Windows, WKWebView on macOS. Electron ships its own Chromium. That is the whole difference between the two rows, and it matters for one reason: MapLibre needs WebGL and has no fallback without it. WebKitGTK's GPU path has known problems on Linux, mostly with NVIDIA drivers. Tauri's [Linux graphics guide](https://v2.tauri.app/develop/debug/linux-graphics/) works around them with `WEBKIT_DISABLE_DMABUF_RENDERER=1`, which disables the faster rendering path, and it advises a non-WebGL fallback, which a map cannot have. Milestone 1 measured this on the field laptop before anything else was built; the results are [below](#milestone-1-results).

### Shopping list

Runtime crates:

| Need | Pick | Replaces | Notes |
| --- | --- | --- | --- |
| Window, bundling | [Tauri 2](https://v2.tauri.app) | the browser | AppImage and `.deb` |
| Async runtime | `tokio` | asyncio | Tauri already runs on it |
| HTTP and WebSocket | `axum` | FastAPI | same paths, same JSON |
| Static files, CORS | `tower-http` | FastAPI's CORS middleware | serves the built frontend; CORS only for the Vite dev server |
| Fan-out to WebSocket clients | `tokio::sync::broadcast` | `websocket_manager.py` | |
| ROS 2 | `ros2-client`, `rustdds` | rclpy, Fast DDS | `jazzy` feature, DDS backend; the Zenoh backend is a feature switch |
| Message types | `serde` structs, generated by a `build.rs` | the vendored `mullet_interfaces` build | see [ROS 2 on the wire](#ros-2-on-the-wire) |
| JSON | `serde_json` | Pydantic | field names stay snake_case, as the frontend reads them |
| Tile download | `reqwest` (rustls) | `urllib` in `tiles.py` | rustls avoids depending on the system OpenSSL |
| Config | `serde_yaml` with `deny_unknown_fields` | `GatewayConfig` | every key required, as today |
| Config and cache paths | `directories` | `Path.home()` | XDG on Linux, the platform folders elsewhere |
| Logging | `tracing`, `tracing-subscriber` | `logging` | also written to a file the operator can attach to a bug report |
| Command line | `clap` | | `--port`, `--domain` |

Tools:

| Need | Pick |
| --- | --- |
| Rust toolchain | stable, through `rustup`; pinned in `rust-toolchain.toml` |
| Tauri CLI | `cargo install tauri-cli` (or `npm i -D @tauri-apps/cli`) |
| Linux build dependencies | `libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `librsvg2-dev`, `patchelf` |
| CI | GitHub Actions, one Linux runner; the smoke test drives the window with `tauri-driver` |
| Build host for Linux | an `ubuntu:22.04` Docker image, locally and in CI, so the AppImage's glibc (2.35) runs everywhere newer |
| Frontend | unchanged: Node, Vite, Vitest |

### Repository layout

The app lives in its own repository, so the frontend, the core and the API types stay in one pull request. This is the layout the brief proposed; the repository's own README is the source of truth:

```text
mullet-earth/
├── frontend/             # the Fly page, from Paddock's UI
├── core/                 # Rust crate: the gateway, usable without a window
│   ├── build.rs          # generates the mullet_interfaces types
│   └── src/
│       ├── main.rs       # mullet-earth, without the window
│       ├── config.rs     # gateway.yaml and the user settings
│       ├── model.rs      # DroneStatus, DroneEvent, ActionResponse ...
│       ├── convert.rs    # ROS message -> model, pure
│       ├── registry.rs   # per-drone state and expiry
│       ├── fleet.rs      # the adapter: discovery, commands, event log
│       ├── dds.rs        # the ros2-client node; the only file that touches DDS
│       └── routes/       # drones, health, websocket, tiles, settings
├── desktop/              # Tauri app: a window around core
│   ├── tauri.conf.json
│   └── src/main.rs
└── docker/               # the ubuntu:22.04 release build image
```

`core` is a library with a thin binary, so the tests need no window.

### Porting map

The gateway's structure carries over file by file. Version 1 ports what the Fly page uses; the mission framework code (load, list, **Start mission** and its interlock) waits for mission packs. The safety boundary carries over too: `dds.rs` subscribes to `/mullet/*` and calls the paths that heartbeats advertise. It never publishes to `/fmu/in/*`.

| Python | Lines | Rust | Notes |
| --- | --- | --- | --- |
| `main.py` | 60 | `core/src/lib.rs` | router, startup and shutdown |
| `settings.py`, `gateway.yaml` | 61 | `config.rs` | same file, same validation; settings add the domain and the interface |
| `models.py` | 167 | `model.rs` | the JSON must stay byte-compatible with `droneTypes.ts` |
| `websocket_manager.py` | 48 | `routes/websocket.rs` | `broadcast` channel |
| `adapters/messages.py` | 273 | `convert.rs` | pure; `EXPECTED_SCHEMA_VERSION` stays the one loud guard |
| `adapters/registry.py` | 99 | `registry.rs` | `ExpiringCache` becomes a map of entries with deadlines |
| `adapters/ros2_adapter.py` | 859 | `fleet.rs` | the bulk of the work: discovery, commands, the mission gate, the event log |
| `adapters/ros_runtime.py` | 258 | `dds.rs` | no spin thread: DDS events arrive as async streams on tokio |
| `routes/drones.py` | 131 | `routes/drones.rs` | |
| `routes/health.py` | 13 | `routes/health.rs` | |
| `routes/websocket.py` | 53 | `routes/websocket.rs` | |
| `routes/tiles.py` | 191 | `routes/tiles.rs` | same disk layout, so an existing cache is reused; same 5000-tile cap |
| `tests/test_drones_api.py` | 740 | Rust unit tests | a full port; golden-JSON contract tests tie the Rust model to the TypeScript types |
| `tests/test_sitl_live.py` | 119 | unchanged | runs against either gateway; the session cookie must be added to it |

One behaviour the Python gateway gets from rclpy must be written by hand: `getattr(heartbeat, name, default)` tolerates a missing field. In Rust, a message whose layout differs from the generated type fails to decode. That is louder and better, but it means a drone on an older `mullet_interfaces` disappears instead of showing defaults. The core must log such decode failures with the sender's GUID, so the operator sees "update the drone" and not an empty fleet.

### ROS 2 on the wire

ROS 2 maps onto DDS with fixed conventions, which `ros2-client` implements:

| ROS 2 | DDS |
| --- | --- |
| topic `/mullet/heartbeat` | topic `rt/mullet/heartbeat` |
| type `mullet_interfaces/msg/DroneHeartbeat` | type `mullet_interfaces::msg::dds_::DroneHeartbeat_` |
| service `/uav_1/mission/ergodic/load` | topics `rq/uav_1/mission/ergodic/loadRequest` and `rr/uav_1/mission/ergodic/loadReply` |
| action `/uav_1/takeoff` | three services (`_action/send_goal`, `_action/cancel_goal`, `_action/get_result`) and two topics (`_action/feedback`, `_action/status`) |
| message encoding | CDR: fields in declaration order, so the Rust struct's field order must match the `.msg` exactly |

That last row is why the types are generated, not written by hand. A `build.rs` of about a hundred lines reads the `.msg`, `.srv` and `.action` files from a `mullet-interfaces` git submodule and writes the structs. Changing the IDL then needs no Rust edit: a rebuild picks it up. The types the core needs:

| Interface | Kind | Used for |
| --- | --- | --- |
| `mullet_interfaces/DroneHeartbeat` | msg | discovery, state, command paths |
| `mullet_interfaces/MissionStatus` | msg | frameworks and their preflight |
| `mullet_interfaces/LocalizationStatus` | msg | the localization badge |
| `mullet_interfaces/LoadMission`, `ListMissions` | srv | deploy, previous missions |
| `mullet_interfaces/Takeoff`, `Land`, `ReturnHome` | action | the flight commands |
| `std_srvs/Trigger`, `std_srvs/SetBool` | srv | start mission, hold, recording |
| `std_msgs/String` | msg | the recorder status (JSON) |
| `builtin_interfaces/Time`, `action_msgs/*`, `unique_identifier_msgs/UUID` | msg | stamps, and the action protocol |

Version 1 uses the heartbeat, the `Takeoff`, `Land` and `ReturnHome` actions and the `hold` service; the rows for missions return with mission packs. The subscriptions use today's QoS: reliable, volatile, depth 5 for the heartbeat and the localization status, depth 10 for mission and recorder status. Reliable on the subscriber side is the strictest choice. A publisher that offers only best effort would never match, so check the real drones' publishers' QoS in milestone 6.

### Settings

What `.env.ros2` and the environment configure today becomes a settings panel. It is one file in the user's config directory (`~/.config/mullet-earth`).

| Setting | Default | Today |
| --- | --- | --- |
| ROS domain | 0 (the fleet); 42 for the simulator | `ROS_DOMAIN_ID` in `.env.ros2` |
| Network interface for DDS | all | none: Fast DDS picks |
| Tile cache directory | `~/.cache/mullet-tiles` | `MULLET_TILE_CACHE` |
| Listen address and port | `127.0.0.1`, a free port | `:8000` |
| Gateway timing (`gateway.yaml`) | the shipped file | the shipped file |

Changing the domain or the interface recreates the DDS participant. Drones reappear within a heartbeat.

The interface setting matters on the field laptop, which has Wi-Fi and Ethernet on the same subnet: DDS can discover a drone on one and send to it on the other. RustDDS has no unicast peer list, so there is no setting for a field router that drops multicast; see the Risks table.

### Packaging

| Target | Artifact | Notes |
| --- | --- | --- |
| Linux | AppImage | runs on any x86_64 distribution with glibc 2.35 or newer; bundles WebKitGTK, so it weighs 89 MB in the spike build |
| Debian and Ubuntu | `.deb` | depends on the system `libwebkit2gtk-4.1`; 3.1 MB in the spike build, and updates with the system |

Windows and macOS are not planned. Release builds run in an `ubuntu:22.04` Docker image, also in CI. The repository is private, the operator downloads the artifact by hand, and there is no in-app updater.

## Inputs and outputs

| Direction | Data | Type |
| --- | --- | --- |
| reads | `/mullet/heartbeat` | `mullet_interfaces/DroneHeartbeat` |
| reads | `/mullet/mission_status` | `mullet_interfaces/MissionStatus` |
| reads | `/mullet/localization_status` | `mullet_interfaces/LocalizationStatus` |
| reads | `/mullet/recorder_status` | `std_msgs/String` (JSON) |
| calls | each drone's `takeoff`, `land`, `return_home` | `mullet_interfaces` actions |
| calls | each drone's `start_mission`, `hold`, and recorder switch | `std_srvs/Trigger`, `std_srvs/SetBool` |
| calls | each framework's `load` and `list` | `mullet_interfaces/LoadMission`, `ListMissions` |
| reads and writes | map tiles | files in the tile cache; HTTPS to OpenFreeMap and AWS Terrain Tiles |
| writes | the operator UI, on `127.0.0.1` only | HTTP and WebSocket |
| writes | logs | files in the user's state directory |

Version 1 reads the heartbeat and calls `takeoff`, `land`, `return_home` and `hold`. The mission status, the recorder, `start_mission` and the framework `load` and `list` rows return with mission packs.

## Contract changes

- **Drone:** none. The core speaks the same topics, actions and services as the Python gateway.
- **Gateway API:** the same paths and JSON, plus `GET` and `PUT /api/settings`. Every `/api` and `/ws` call now needs the per-launch session cookie, so `test_sitl_live.py` and any script using `curl` must send it.
- **mullet-interfaces:** becomes a git submodule of `mullet-earth` instead of a clone in `gateway/vendor/`. The recorder status, still a JSON string outside the IDL, is a good time to move into `mullet-interfaces` as a real message.
- **Frontend:** `gatewayUrl` falls back to the page's own origin. A settings panel is added.

## Milestones

Each milestone ends in something testable and in one reviewed pull request. The effort figures come from the first plan, which assumed one person who knows the stack and is new to Rust GUI packaging; they are guesses to plan with, not commitments, and they predate the 2026-12-07 decisions. Milestones with no figure are not estimated yet.

| # | Milestone | Done when | Effort |
| --- | --- | --- | --- |
| 0 | **Repository and CI** | `skymule-ai/mullet-earth` exists, and CI runs the strict lints, the tests and the golden-JSON contract tests on every pull request | not estimated |
| 1 | **Spike** (done: go) | the go/no-go answers are written on this page | 2–3 days |
| 2 | **Operator UI** | the Fly page (fleet map, takeoff, hold, return home, land, event log, a disabled **Record** button) builds and passes its tests against the golden JSON | not estimated |
| 3 | **Read-only core** | the Fly page shows `mullet-sim`'s fleet live through `core`, with the event log | 1 week |
| 4 | **Core at parity** | every endpoint and message the Fly page uses; the commands work against `mullet-sim`; the golden-JSON tests pass in Rust and in TypeScript | 2 weeks |
| 5 | **Desktop app** | an AppImage and a `.deb`, built in the `ubuntu:22.04` image, start the window on `core` | 1 week |
| 6 | **Field sortie** | the app flies the real fleet on domain 0 from the field laptop | not estimated |
| 7 | **v1.0 release** | CI builds the artifacts on a tag; this brief is renamed to Mullet Earth | 3 days |

**0. Repository and CI.** Create the private repository, the Rust and frontend toolchains, the `ubuntu:22.04` build image, and the gates: strict lints, typed errors, tests and the contract tests.

**1. Spike.** Four questions, answered on the field laptop, not a development machine. The answers are in [Milestone 1 results](#milestone-1-results).

- (a) *Does MapLibre run well in WebKitGTK?* Wrap the frontend in a Tauri window, open the Fly map and the Plan page's 3D view with buildings and terrain, and read the frame times. Compare Wayland and X11, the iGPU and the NVIDIA GPU, with and without `WEBKIT_DISABLE_DMABUF_RENDERER=1`, and as an AppImage, since the AppImage runtime can force X11. If it is not smooth, use Electron.
- (b) *Does `ros2-client` talk to the drones?* Write a small Rust program that prints `/mullet/heartbeat` from `mullet-sim`, calls `uav_1`'s `hold` service, and sends `Takeoff` and `Land` goals. Then run it over Wi-Fi against a real drone. If either fails, use the Python sidecar.
- (c) *Can the core choose the network DDS uses?* The field laptop has Wi-Fi and Ethernet on the same subnet.
- (d) *Can CI drive the window?* An app smoke test needs it.

**2. Operator UI.** The Fly page, rebuilt in the new repository with the same operator UI as Paddock. The **Record** button is shown and disabled. No mission frameworks, Plan page, **Start mission** or tile prefetch.

**3. Read-only core.** `dds.rs`, `convert.rs`, `registry.rs`, the `GET` routes, the WebSocket and the session cookie. The frontend under Vite, with `VITE_GATEWAY_URL` pointing at `core`, shows the fleet. Nothing can command a drone yet, which makes this a safe first deployment beside the Python gateway.

**4. Core at parity.** The commands that the Fly page sends (takeoff, hold, return home, land), the event log, and the tiles the map reads. The heartbeat fixtures and the golden JSON pass in both languages.

**5. Desktop app.** `desktop/` starts `core` in-process on a free port and opens the window on it. Add the settings panel and the bundling, in the build image.

**6. Field sortie.** Fly a full sortie with the app in the field: takeoff, hold, return home, land. This also checks what the spike could not: the real drones' heartbeat over Wi-Fi, and their publishers' QoS.

**7. v1.0 release.** Tag-driven CI, an install section in the [Paddock](../on-field/paddock.md) page, and the rename of this brief.

### Milestone 1 results

Measured on 2026-12-07 on the field laptop: a ThinkPad with Ubuntu 26.04, GNOME on Wayland, an Intel Arc (Arrow Lake) iGPU and an NVIDIA RTX PRO 500 Blackwell GPU, WebKitGTK 2.52.6 and Tauri 2.13.

**Method.** A bare Tauri window on Paddock's built UI, served by a tile-only Paddock gateway (no ROS) and driven through `tauri-driver` and WebKitWebDriver. The frame times come from `requestAnimationFrame` over 6 s, for two scenes: the Fly map while dragging, and the Plan page's 3D view over Padova (zoom 16.5, pitch 60 degrees, terrain and building extrusions on) while the camera orbits at 30 degrees/s.

| Configuration | GL renderer | Fly drag: fps (p95 ms) | 3D orbit: fps (p95 ms, max ms) |
| --- | --- | --- | --- |
| Wayland, Intel iGPU (default) | Mesa Intel (ARL), DMA-BUF hardware buffers | 58.8 (17) | 58.8 (24, 32) |
| Wayland, Intel, `WEBKIT_DISABLE_DMABUF_RENDERER=1` | acceleration policy "never" | 58.8 (21) | 47.6 (26, 46) |
| X11 (XWayland), Intel | Mesa Intel (ARL) | 58.8 (44) | 12.8 (99, 111) |
| Wayland, NVIDIA PRIME offload | NVIDIA, shared-memory buffers | 58.8 (18) | 38.5 (65, 138; 21 frames over 50 ms) |
| X11, NVIDIA PRIME offload | NVIDIA, shared-memory buffers | 41.7 (34) | 37.0 (36, 60) |
| Wayland, NVIDIA, no DMA-BUF renderer | acceleration policy "never" | 50.0 (24) | 45.5 (29, 45) |
| AppImage, Wayland, Intel | Mesa Intel (ARL) | 58.8 (17) | 58.8 (18, 27) |
| Release binary (what the `.deb` installs), Wayland, Intel | Mesa Intel (ARL) | 58.8 (17) | 58.8 (18, 23) |

**Answer (a): yes.** MapLibre runs smoothly in WebKitGTK on the field laptop in the default configuration: native Wayland on the iGPU the compositor uses. The app sets no WebKit environment workaround. Forcing X11 or NVIDIA offload, or disabling the DMA-BUF renderer, only makes it slower. X11 makes the 3D view unusable (13 fps), which matters for the 3D builders of mission packs on X11 sessions; this risk stays. Electron is not needed.

**Packaging**, from the spike build on Ubuntu 26.04:

- The AppImage is 89 MB (274 MB unpacked), and the `.deb` is 3.1 MB.
- The AppImage uses the static type2 runtime, so it needs no `libfuse2`. Its GTK hook no longer forces `GDK_BACKEND=x11`. It runs with Ubuntu's AppArmor restriction on unprivileged user namespaces enabled.
- Built on 26.04, the binary needs glibc 2.39. That confirms building releases on Ubuntu 22.04.

**Answer (b): yes, in SITL.** A probe of about 250 lines with `ros2-client` 0.12.1 (DDS backend, `jazzy` feature) ran against `mullet-sim` (PX4 SITL and `mullet_core`, Fast DDS, Jazzy) on domain 42:

- `/mullet/heartbeat` decodes with hand-written structs: `schema_version` 3 and every command path, at about 10 Hz, with the first sample 1.2 s after start and zero decode errors.
- `uav_1`'s `hold` (`std_srvs/Trigger`) answers in about 2 ms, and `mullet_core`'s refusal text arrives intact.
- A `Takeoff` goal (2 m) is accepted in 32 ms, and the drone reaches `HOLD`, armed, in OFFBOARD. A `Land` goal is accepted in 17 ms, and the drone returns to `IDLE`, disarmed.
- Jazzy's type hashes caused no matching problem.
- A 10 s read-only listen on domain 0 heard no drone, because none was powered on the network. The real-drone check moves to milestone 6.
- An empty ROS 2 message (the `Land` and `ReturnHome` goals, the `Trigger` request) carries one placeholder byte on the wire (`structure_needs_at_least_one_member`).

**Answer (c): the interface, not peers.** RustDDS 0.15 can limit discovery and multicast to chosen local addresses (`DomainParticipantBuilder::with_only_networks`), and `ros2-client` accepts such a participant (`Context::from_domain_participant`). There is no unicast peer list.

**Answer (d): yes.** `tauri-driver` with WebKitWebDriver drives the Tauri window on WebKitGTK 2.52. It ran every measurement above, so the app smoke test in CI is feasible.

The spike code is on the branch `spike/m1` of mullet-earth and is never merged.

## Done when

- On a fresh Ubuntu 22.04 or 24.04 laptop with no ROS, no Docker and no clone of anything, the operator downloads the AppImage and runs it.
- Within 5 s of starting, with drones powered, every `uav_N` on domain 0 is listed.
- In SITL and in the field, Takeoff, Hold, Return home and Land behave as they do in the web Paddock.
- The Fly map stays smooth on the field laptop.
- Record the AppImage size, the cold start time and the memory use next to the Python gateway's, on this page.

## Starting points

- `mullet-paddock/gateway/`: the code to copy. `adapters/ros2_adapter.py` holds most of the behaviour; `adapters/messages.py` and `models.py` hold the shapes.
- `mullet-paddock/README.md`, Gateway API and Testing: the endpoint list the core must match, and the sharp edges (a refused command is HTTP 200 with `accepted: false`, takeoff needs a body).
- `mullet-paddock/CLAUDE.md`, Upstream contract with mullet-core: what fails quietly today and must fail loudly in the core.
- The branch `spike/m1` of `skymule-ai/mullet-earth`: the measurement harness and the ROS 2 probe of milestone 1.
- [`ros2-client`](https://github.com/jhelovuo/ros2-client): its examples for subscriptions, service clients and the action client, and its Jazzy interoperability notes.
- Tauri 2: [AppImage](https://v2.tauri.app/distribute/appimage/) and [Linux graphics issues](https://v2.tauri.app/develop/debug/linux-graphics/).

## Open questions

### To decide

- **Mission packs.** [Mission packs](mission-packs.md) load builder bundles at runtime. When packs return, the core must serve installed packs from the user's data directory (`/packs/<id>/...`), on the same origin as the UI. Plan the route then.
- **Recording.** A window in Earth where the operator picks the topics to record. Confirming it starts a `record` service in mullet-base's compose, detached, which runs until a stop signal. The questions are which side owns the topic list, how the stop signal reaches the service, and what the **Record** button shows in the meantime. The button is disabled in version 1.

### Decided

- **Platforms.** Linux only: an AppImage and a `.deb`.
- **Zenoh.** `ros2-client` 0.12.1 has a Zenoh backend behind a Cargo feature; DDS now, and a feature switch if the fleet moves to `rmw_zenoh`.
- **`--serve`.** Dropped from version 1; the core listens on `127.0.0.1` only, with a session cookie and `Host` and `Origin` checks.
- **The Python gateway's tests.** Ported in full, with golden-JSON contract tests between Rust and TypeScript.

### Risks

| Risk | Status | Impact | How we notice | Mitigation |
| --- | --- | --- | --- | --- |
| WebKitGTK renders MapLibre slowly or blank on the field laptop's GPU | resolved for Wayland and the Intel iGPU: 58.8 fps | the Fly and Plan pages are unusable | milestone 1, question (a) | none needed; Electron stays the fallback |
| An X11 session makes the 3D view slow | open: 12.8 fps on the field laptop | the 3D builders of mission packs are unusable | milestone 1 | use a Wayland session; revisit before mission packs |
| RustDDS does not interoperate with the drones' Fast DDS over Wi-Fi | resolved in SITL; real drone pending (milestone 6) | no fleet | milestone 1, question (b); milestone 6 | Python sidecar with a packed ROS environment |
| Jazzy's type hashes in discovery are rejected by one side | resolved: no matching problem | topics do not match | milestone 1 | none needed |
| Multicast is dropped by the field router | open | no discovery | drones missing in the field, present on a cable | the interface setting limits DDS to one network; RustDDS has no unicast peer list, so revisit if it happens |
| A drone on an older `mullet_interfaces` fails to decode | open | the drone is invisible | decode errors in the log | a clear "update the drone" event, keyed by the sender |
| The Rust port drifts from the Python gateway while both exist | open | two behaviours | `test_sitl_live.py` and the golden-JSON tests | golden-JSON contract tests in CI |
