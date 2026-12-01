# Paddock desktop app

## Goal

Paddock becomes one file an operator downloads and runs: an AppImage or a `.deb` on Linux, and maybe an installer on Windows and macOS. Starting it opens a window with the Fly and Plan pages, and the fleet appears in it. The operator needs no browser, no Docker, no ROS 2 install, no clone of `mullet-interfaces` and no `make dev`.

The app still draws its UI with web technology, inside its own window. The operator's workflow, the pages and the safety boundary do not change. What goes away is the setup around them. Today the gateway needs ROS 2 Jazzy, so it runs in a Docker image built on the laptop, and the UI runs in a separate Vite server that the operator opens in a browser.

## Fits into the stack as

A new packaging for [mullet-paddock](../stack/paddock.md), and a rewrite of its gateway. The React frontend stays.

### What changes and what stays

| Part | Today | Desktop app |
| --- | --- | --- |
| Operator UI | React, Vite, MapLibre, in a browser tab | the same build, in a native window |
| Gateway | FastAPI and rclpy, 2.2k lines of Python, in a Docker image with ROS 2 Jazzy | a Rust core, in the same process as the window |
| ROS 2 link | rclpy over Fast DDS | `ros2-client` over RustDDS: pure Rust, no ROS install |
| `mullet_interfaces` types | built from a clone vendored at `gateway/vendor/` | generated at compile time from the same `.msg`, `.srv` and `.action` files |
| Configuration | `.env.ros2`, `MULLET_*` variables, `gateway.yaml` | a settings panel, stored in the user's config directory; `gateway.yaml` stays as the source of the defaults |
| Tile cache | `~/.cache/mullet-tiles` on the host, `.tile-cache/` in Docker | `~/.cache/mullet-tiles`, as on the host today |
| Start | `make dev`, or `make ros2-dev` and `make frontend-dev` | double-click, or `paddock` in a terminal |
| Serving a tablet on the field network | the Vite dev server | `paddock --serve`: the same binary with no window, listening on the LAN |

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
- The window needs no Tauri IPC at all. Settings are API endpoints like the rest, so they also work in `--serve` mode from a tablet.
- The live SITL test (`gateway/tests/test_sitl_live.py`) speaks HTTP, so it runs against the Rust core unchanged.

The core listens on `127.0.0.1` only. `--serve` must be passed explicitly to listen on the LAN, because the API has no authentication and can command the fleet.

### Why Rust: the ROS 2 problem

The hard part is not the window: Tauri, Electron and a native toolkit can all show one. It is the ROS 2 link. rclpy and rclcpp link against `rcl` and a DDS vendor library, so they need ROS 2 installed or bundled. A pure-Rust implementation of DDS and of the ROS 2 conventions on top of it does not. It compiles into the binary like any other crate, and that is what makes "download and run" possible.

[`ros2-client`](https://github.com/jhelovuo/ros2-client) (by Atostek, on [RustDDS](https://github.com/jhelovuo/RustDDS)) is that implementation. It links to no rcl, rclcpp or non-Rust DDS library. Version 0.10 targets Jazzy by default and publishes interoperability tests. It implements publishers, subscriptions, service clients, and an action client built from the goal, cancel and result services and the feedback and status topics, which is how ROS 2 actions work on the wire. The gateway needs nothing else.

### Options

| Option | UI | ROS 2 link | Runs with nothing installed | Reuses today's code | Verdict |
| --- | --- | --- | --- | --- | --- |
| **Tauri 2 + Rust core** | today's React build | `ros2-client` | yes | all 8.3k lines of TypeScript; the 2.2k-line gateway is ported | **recommended** |
| Tauri 2 + Python gateway as a sidecar | today's React build | rclpy, in a ROS environment packed with pixi | yes, at about 1 GB | everything | plan B, if RustDDS cannot talk to the drones |
| Electron + Rust core | today's React build, in bundled Chromium | `ros2-client` | yes, at about 150 MB more | everything | plan B, if WebKitGTK cannot run MapLibre well |
| Native Rust UI (egui, iced, Slint) | rewritten | `ros2-client` | yes | none | no: no Rust map library matches MapLibre's 3D terrain, extrusions and vector tiles, and [Mission packs](mission-packs.md) need a JavaScript host |
| Qt/QML, like QGroundControl | rewritten | rclcpp | only by bundling ROS | none | no |

Tauri uses the system webview: WebKitGTK on Linux, WebView2 on Windows, WKWebView on macOS. Electron ships its own Chromium. That is the whole difference between the two rows, and it matters for one reason: MapLibre needs WebGL and has no fallback without it. WebKitGTK's GPU path has known problems on Linux, mostly with NVIDIA drivers. Tauri's [Linux graphics guide](https://v2.tauri.app/develop/debug/linux-graphics/) works around them with `WEBKIT_DISABLE_DMABUF_RENDERER=1`, which disables the faster rendering path, and it advises a non-WebGL fallback, which a map cannot have. Milestone 1 measures this on the field laptop before anything else is built.

### Shopping list

Runtime crates:

| Need | Pick | Replaces | Notes |
| --- | --- | --- | --- |
| Window, bundling | [Tauri 2](https://v2.tauri.app) | the browser | AppImage, `.deb`, `.rpm`; `.msi` on Windows; `.dmg` on macOS |
| Async runtime | `tokio` | asyncio | Tauri already runs on it |
| HTTP and WebSocket | `axum` | FastAPI | same paths, same JSON |
| Static files, CORS | `tower-http` | FastAPI's CORS middleware | serves the built frontend; CORS only for the Vite dev server |
| Fan-out to WebSocket clients | `tokio::sync::broadcast` | `websocket_manager.py` | |
| ROS 2 | `ros2-client`, `rustdds` | rclpy, Fast DDS | `jazzy` feature |
| Message types | `serde` structs, generated by a `build.rs` | the vendored `mullet_interfaces` build | see [ROS 2 on the wire](#ros-2-on-the-wire) |
| JSON | `serde_json` | Pydantic | field names stay snake_case, as the frontend reads them |
| Tile download | `reqwest` (rustls) | `urllib` in `tiles.py` | rustls avoids depending on the system OpenSSL |
| Config | `serde_yaml` with `deny_unknown_fields` | `GatewayConfig` | every key required, as today |
| Config and cache paths | `directories` | `Path.home()` | XDG on Linux, the platform folders elsewhere |
| Logging | `tracing`, `tracing-subscriber` | `logging` | also written to a file the operator can attach to a bug report |
| Command line | `clap` | | `--serve`, `--port`, `--domain` |
| Updates, optional | `tauri-plugin-updater` | | signed updates from GitHub Releases |

Tools:

| Need | Pick |
| --- | --- |
| Rust toolchain | stable, through `rustup`; pinned in `rust-toolchain.toml` |
| Tauri CLI | `cargo install tauri-cli` (or `npm i -D @tauri-apps/cli`) |
| Linux build dependencies | `libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `librsvg2-dev`, `patchelf` |
| CI | GitHub Actions with `tauri-apps/tauri-action`, one runner per OS |
| Build host for Linux | the oldest Ubuntu we support (22.04), so the AppImage's glibc runs everywhere newer |
| Frontend | unchanged: Node, Vite, Vitest |

### Repository layout

The app lives in `mullet-paddock`, so the frontend, the core and the API types stay in one pull request:

```text
mullet-paddock/
├── frontend/             # unchanged
├── core/                 # Rust crate: the gateway, usable without a window
│   ├── build.rs          # generates the mullet_interfaces types
│   └── src/
│       ├── main.rs       # paddock --serve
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
├── gateway/              # the Python gateway, until milestone 5
└── docker/
```

`core` is a library with a thin binary, so `--serve` and the desktop app run the same code and the tests need no window.

### Porting map

The gateway's structure carries over file by file. The safety boundary carries over too: `dds.rs` subscribes to `/mullet/*` and calls the paths that heartbeats advertise. It never publishes to `/fmu/in/*`.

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
| `tests/test_drones_api.py` | 740 | Rust unit tests | the heartbeat fixtures become JSON shared by both suites until the Python gateway retires |
| `tests/test_sitl_live.py` | 119 | unchanged | runs against either gateway |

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

The subscriptions use today's QoS: reliable, volatile, depth 5 for the heartbeat and the localization status, depth 10 for mission and recorder status. Reliable on the subscriber side is the strictest choice. A publisher that offers only best effort would never match, so check the publishers' QoS in milestone 1.

### Settings

What `.env.ros2` and the environment configure today becomes a settings panel. It is stored in the user's config directory (`~/.config/mullet-paddock/settings.yaml`), and also reachable from the command line for `--serve`.

| Setting | Default | Today |
| --- | --- | --- |
| ROS domain | 0 (the fleet); 42 for the simulator | `ROS_DOMAIN_ID` in `.env.ros2` |
| Network interface for DDS | all | none: Fast DDS picks |
| Peers (unicast discovery) | none | none |
| Tile cache directory | `~/.cache/mullet-tiles` | `MULLET_TILE_CACHE` |
| Listen address and port | `127.0.0.1`, a free port | `:8000` |
| Gateway timing (`gateway.yaml`) | the shipped file | the shipped file |

Changing the domain or the interface recreates the DDS participant. Drones reappear within a heartbeat.

The interface setting matters on the field laptop, which has Wi-Fi and Ethernet on the same subnet: DDS can discover a drone on one and send to it on the other. Unicast peers are the way out when the field router drops multicast.

### Packaging

| Target | Artifact | Notes |
| --- | --- | --- |
| Linux | AppImage | runs on any distribution with a newer glibc than the build host; bundles WebKitGTK, so it weighs tens of MB |
| Debian and Ubuntu | `.deb` | depends on the system `libwebkit2gtk-4.1`; smaller, and updates with the system |
| Windows | `.msi` | WebView2 ships with Windows 10 and 11; the firewall asks once for DDS |
| macOS | `.dmg` | needs a signing identity and notarization to open without warnings |

Releases are built by CI on a version tag and attached to a GitHub Release. The updater plugin can then offer new versions inside the app. Updates are signed, and an update never installs while a drone is armed.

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
| writes | the operator UI, and with `--serve` the same API on the LAN | HTTP and WebSocket |
| writes | logs | files in the user's state directory |

## Contract changes

- **Drone:** none. The core speaks the same topics, actions and services as the Python gateway.
- **Gateway API:** unchanged, plus `GET` and `PUT /api/settings`. The frontend, `test_sitl_live.py` and any script using `curl` keep working.
- **mullet-interfaces:** becomes a git submodule of `mullet-paddock` instead of a clone in `gateway/vendor/`. The recorder status, still a JSON string outside the IDL, is a good time to move into `mullet-interfaces` as a real message.
- **Frontend:** `gatewayUrl` falls back to the page's own origin. A settings panel is added.

## Milestones

Each milestone ends in something testable. The effort figures assume one person who knows the stack and is new to Rust GUI packaging; they are guesses to plan with, not commitments.

| # | Milestone | Done when | Effort |
| --- | --- | --- | --- |
| 1 | **Spike** | the two go/no-go answers below are written on this page | 2–3 days |
| 2 | **Read-only core** | the Fly page shows `mullet-sim`'s fleet live through `core`, with the event log | 1 week |
| 3 | **Core at parity** | every endpoint and message; `test_sitl_live.py` passes against `core` | 2 weeks |
| 4 | **Desktop app** | an AppImage and a `.deb` fly the real fleet on domain 0 from the field laptop | 1 week |
| 5 | **Releases** | CI builds the artifacts on a tag; the Python gateway and its Docker image are removed | 3 days |

**1. Spike.** Two questions, answered on the field laptop, not a development machine:

- *Does MapLibre run well in WebKitGTK?* Wrap today's frontend in a Tauri window pointed at today's Docker gateway. Open the Plan page's 3D view with buildings and terrain, drag a density blob, and read the frame rate in the WebKit inspector. Do it with and without `WEBKIT_DISABLE_DMABUF_RENDERER=1`, on X11 and on Wayland, and as an AppImage, since the AppImage runtime can force X11. If it is not smooth, use Electron.
- *Does `ros2-client` talk to the drones?* Write a 50-line Rust program that prints `/mullet/heartbeat` from `mullet-sim`, calls `uav_1`'s `hold` service, and sends a `takeoff` goal. Then run it over Wi-Fi against a real drone. If either fails, use the Python sidecar.

**2. Read-only core.** `dds.rs`, `convert.rs`, `registry.rs`, the `GET` routes and the WebSocket. The frontend under Vite, with `VITE_GATEWAY_URL` pointing at `core`, shows the fleet. Nothing can command a drone yet, which makes this a safe first deployment beside the Python gateway.

**3. Core at parity.** The commands, the mission interlock (`start-mission` refused unless a framework is `READY` or `PAUSED`), mission load and list, recording, tiles and prefetch. The heartbeat fixtures from `test_drones_api.py` pass in both suites.

**4. Desktop app.** `desktop/` starts `core` in-process on a free port and opens the window on it. Add the settings panel and the bundling. Fly a full sortie with it in the field: takeoff, deploy an ergodic mission, start, hold, return home, land.

**5. Releases.** Tag-driven CI, an install section in the [Paddock](../on-field/paddock.md) page, and the Docker gateway removed. `make dev` runs `core` and Vite.

## Done when

- On a fresh Ubuntu 22.04 or 24.04 laptop with no ROS, no Docker and no clone of anything, the operator downloads the AppImage and runs it.
- Within 5 s of starting, with drones powered, every `uav_N` on domain 0 is listed.
- In SITL and in the field, Takeoff → Start mission → Hold → Return home → Land and an `ergodic/3` deploy behave as they do in the web Paddock. `test_sitl_live.py` passes against the app.
- The Plan page's 3D view stays smooth while editing on the field laptop.
- Record the AppImage size, the cold start time and the memory use next to the Python gateway's, on this page.

## Starting points

- `mullet-paddock/gateway/`: the code to port. `adapters/ros2_adapter.py` holds most of the behaviour; `adapters/messages.py` and `models.py` hold the shapes.
- `mullet-paddock/README.md`, Gateway API and Testing: the endpoint list the core must match, and the sharp edges (a refused command is HTTP 200 with `accepted: false`, takeoff needs a body).
- `mullet-paddock/CLAUDE.md`, Upstream contract with mullet-core: what fails quietly today and must fail loudly in the core.
- [`ros2-client`](https://github.com/jhelovuo/ros2-client): its examples for subscriptions, service clients and the action client, and its Jazzy interoperability notes.
- Tauri 2: [AppImage](https://v2.tauri.app/distribute/appimage/), [Linux graphics issues](https://v2.tauri.app/develop/debug/linux-graphics/), and the updater plugin.

## Open questions

### Decisions

- **Platforms.** Linux only, or Windows and macOS too? Each adds a CI runner, a signing identity and a field test. Windows also adds a firewall prompt for DDS multicast.
- **Zenoh.** If the fleet ever moves to `rmw_zenoh` for its Wi-Fi link, the core uses the `zenoh` crate (also Rust) instead of `ros2-client`. Decide before milestone 3, because `dds.rs` is the only file that changes, and only if the decision is made first.
- **Keep `--serve`?** It costs nothing to keep, and gives the field a tablet view, but an unauthenticated LAN API that commands drones needs at least a token before it leaves the field network.
- **The Python gateway's tests.** Port them to Rust, or keep them as a black-box HTTP suite that runs against `core`? The second keeps one suite for both gateways during the transition.
- **Mission packs.** [Mission packs](mission-packs.md) load builder bundles at runtime. The core must serve installed packs from the user's data directory (`/packs/<id>/...`), on the same origin as the UI. Plan the route in milestone 3.

### Risks

| Risk | Impact | How we notice | Mitigation |
| --- | --- | --- | --- |
| WebKitGTK renders MapLibre slowly or blank on the field laptop's GPU | the Plan page is unusable | spike, first question | Electron; the core is unchanged |
| RustDDS does not interoperate with the drones' Fast DDS over Wi-Fi | no fleet | spike, second question | Python sidecar with a packed ROS environment |
| Jazzy's type hashes in discovery are rejected by one side | topics do not match | spike | the `ros2-client` version with Jazzy support; report upstream |
| Multicast is dropped by the field router | no discovery | drones missing in the field, present on a cable | unicast peers in the settings |
| A drone on an older `mullet_interfaces` fails to decode | the drone is invisible | decode errors in the log | a clear "update the drone" event, keyed by the sender |
| The Rust port drifts from the Python gateway while both exist | two behaviours | `test_sitl_live.py` and the shared fixtures | keep the transition short; freeze gateway features during milestone 3 |
