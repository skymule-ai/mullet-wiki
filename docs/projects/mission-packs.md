# Mission packs

*A working name. The idea: an open standard that lets anyone add a mission type to Paddock without touching Paddock.*

## Goal

Anyone can write a new kind of mission, such as ergodic search, coverage control, a lawnmower survey or an orbit inspection, and plug it into Paddock. They need no change to Paddock and no help from us. A mission type ships as a **mission pack**: one repository, with one version, that holds three things:

- the planner that flies the mission on the drone,
- the builder the operator plans it with on Paddock's map,
- the spec format between the two.

We publish the standard, a template, an SDK and a conformance test as open source, with a few packs of our own as working examples.

A ground control station usually ships its planners built in. QGroundControl's Survey, Corridor Scan and Structure Scan are part of QGroundControl, and adding a fourth means changing QGroundControl. Paddock instead becomes a host for packs, the way an editor hosts extensions. The ergodic builder becomes one pack among others, no longer part of Paddock.

## The idea, sorted out

### Half of it exists already

A mission in the stack today has two halves, and only one of them is pluggable.

The **drone half is already a standard.** [Frameworks](../frameworks/index.md) is a written contract: publish `MissionStatus`, serve `LoadMission` and `ListMissions`, stream `MissionCommand` while the supervisor is in `MISSION`, never touch `/fmu/in`. Paddock discovers a framework from `/mullet/mission_status` alone. Any node that follows those rules shows up in Paddock without a change to Paddock or to `mullet_core`.

The **ground half is hard-coded.** For a new framework to be usable, someone must change Paddock in five places:

| Where | What is hard-coded |
| --- | --- |
| `frontend/src/features/missions/frameworks.ts` | the list of frameworks is a `const` with one entry, `ergodic` at `ergodic/3` |
| `frontend/src/components/missions/MissionBuilderPage.tsx` | `framework?.framework === "ergodic" ? <ErgodicBuilder ... />`; it also calls the ergodic draft store and `fromSpec` directly to open stored missions |
| `frontend/src/components/shell/MapTools.tsx` | imports the ergodic draft store |
| `frontend/src/features/missions/ergodic/`, `components/missions/ergodic/` | the builder itself, about 3.7k lines, and its tests in `frontend/src/test/` |
| `frontend/src/features/missions/ergodic/gmm.ts` | copies `inflation_radius`, the grid resolutions and `MAX_GRID_CELLS` from `ergodic_mppi`'s `deploy/` by hand ("change them together") |

The project makes the ground half pluggable, gives the spec a machine-readable schema, and puts both halves into one versioned unit.

### What exists and what is missing

| Part | Today | After this project |
| --- | --- | --- |
| Framework (drone) | a written contract, one implementation | the same contract, plus an SDK that implements its boilerplate |
| Spec | JSON whose `schema` key reads `name/major`; the format is described in prose | the same, plus a JSON Schema file in the pack |
| Builder (Paddock) | compiled into Paddock | a plugin Paddock loads at runtime through a versioned API |
| Shared constants | copied by hand across two repositories | in one place in the pack |
| Packaging | a Docker image for the framework; the builder ships with Paddock | one repository, one version, one release |
| Checking a framework follows the rules | by reading its code | a conformance test against `mullet-sim` |

### Vocabulary

| Term | Meaning |
| --- | --- |
| **Mission type** | A kind of mission, e.g. ergodic search or coverage. Named by its spec schema, e.g. `coverage/1`. |
| **Framework** | The drone half. A ROS 2 node that validates a spec, runs its preflight and streams `MissionCommand` in `MISSION`. The same thing [Frameworks](../frameworks/index.md) describes today. |
| **Builder** | The ground half. A JavaScript module Paddock mounts on the Plan page. It draws on the map and writes a spec. |
| **Spec** | The JSON document a builder writes and a framework accepts. A JSON Schema file in the pack fixes its format. |
| **Pack** | One repository and one version holding a framework, a builder, the schema and example specs. |
| **Host** | Paddock. It gives a builder the map, the target drone and deployment, and contains nothing specific to a mission type. |
| **Builder API** | What the host gives a builder, and what a builder must give back. Versioned on its own, as `paddock_api`. |
| **Standard** | This page once it is finished: the framework rules, the builder API, the pack layout and the versioning rules. |

### A mission through a pack

```mermaid
sequenceDiagram
    actor A as Pack author
    actor O as Operator
    participant P as Paddock (host)
    participant B as Builder (pack)
    participant F as Framework (pack, on the drone)
    participant C as mullet_core
    A->>F: deploy the framework image on the Orin
    A->>P: publish the pack; the operator installs it
    F-)P: MissionStatus: framework, spec_schema, EMPTY
    O->>P: Plan, pick a drone and the pack
    P->>B: mount(host, panel)
    O->>B: draw and set parameters
    B->>P: getSpec() returns the spec and its warnings
    P->>P: validate against the pack's JSON Schema
    P->>F: LoadMission(spec)
    F-)P: MissionStatus: PREPARING, then READY
    O->>P: Start mission
    P->>C: start_mission
    loop while in MISSION
        F-)C: MissionCommand
    end
```

Everything from `LoadMission` down is today's flow, unchanged. The project adds what is above it.

### Who does what

The rule stays as it is today: the builder warns, the drone decides.

| Concern | Host (Paddock) | Builder | Framework |
| --- | --- | --- | --- |
| Map, basemap, terrain, the 2D/3D switch, the camera | ✔ | draws its own layers | |
| Drone list, the target drone, offline planning | ✔ | reads the target drone | |
| Undo and redo, their shortcuts | ✔ (keeps the history) | gives and takes its state | |
| Open a spec file, download the spec, download the area's tiles | ✔ | reads and writes specs | |
| Drawing tools and parameter panels | | ✔ | |
| Writing the spec | | ✔ | |
| Schema check | ✔ (the pack's JSON Schema) | adds its own warnings | ✔ has the final say |
| Deploy (`LoadMission`), previous missions (`ListMissions`) | ✔ | | serves them |
| Preflight, `READY`, flying, `DONE`, `FAULT` | shows them | | ✔ |
| Takeoff, start, hold, return home, land | ✔ (supervisor commands) | | calls `hold` when done |

A builder never talks to a drone. It has no way to send a command, deploy a spec or call ROS; only the host does.

## Fits into the stack as

| Repository | Change |
| --- | --- |
| `mullet-paddock` | The Plan page loads builders through the builder API. `frameworks.ts` lists installed packs instead of a constant. `MissionBuilderPage.tsx` and `MapTools.tsx` stop importing anything ergodic. The gateway serves installed packs. |
| `ergodic_mppi` | Becomes the first pack. Its builder moves in from Paddock, with its tests. The constants `gmm.ts` copies are read from one file. |
| A new `mission-pack-template` | The repository a pack author copies. |
| A new `mission-pack-sdk` | The framework base class (Python first) and the conformance test. The builder API's TypeScript types are published from `mullet-paddock` as an npm package. |
| `mullet-interfaces` | No change for single-drone packs. |
| `mullet-wiki` | [Frameworks](../frameworks/index.md) becomes the drone half of the standard. Each published pack gets a page under Frameworks. |

### Pack layout

```text
coverage-pack/
├── pack.json                     # the manifest
├── schema/
│   └── coverage-1.schema.json    # JSON Schema of coverage/1
├── examples/                     # golden specs, used by both halves' tests
│   ├── small-field.json
│   └── rotated-polygon.json
├── builder/                      # TypeScript; builds to dist/builder.js
│   ├── src/index.ts
│   └── package.json
├── framework/                    # ROS 2 package and its Dockerfile, for the Orin
│   ├── coverage_framework/
│   └── Dockerfile
├── shared/
│   └── limits.json               # constants both halves read
├── LICENSE
└── README.md                     # what the mission does, its parameters, how to fly it
```

The `examples/` folder is what ties the halves together. The builder's tests check that `fromSpec` then `getSpec` gives back each example, and that each example passes the schema. The framework's tests check that it accepts each example and runs its preflight. A change to the spec that breaks one half breaks the pack's own CI, never a flight.

### The manifest

```json
{
  "id": "coverage",
  "name": "Coverage survey",
  "version": "1.2.0",
  "spec_schema": "coverage/1",
  "reads": ["coverage/1"],
  "paddock_api": 1,
  "robots": "single",
  "builder": "builder/dist/builder.js",
  "schema": "schema/coverage-1.schema.json",
  "framework_image": "ghcr.io/<org>/coverage-framework:1.2.0",
  "license": "Apache-2.0",
  "homepage": "https://github.com/<org>/coverage-pack"
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Unique and lowercase. It must equal the `framework` the drone advertises in `MissionStatus`. |
| `name` | yes | What the operator reads in the framework picker. |
| `version` | yes | The pack's own semantic version. Both halves are released together under it. |
| `spec_schema` | yes | The one schema the builder writes and the framework accepts. |
| `reads` | no | Older schemas the builder can still open, e.g. `ergodic/2` for an old file. Defaults to `[spec_schema]`. |
| `paddock_api` | yes | The builder API version the builder needs. |
| `robots` | yes | `single` today. `multi` is reserved for fleet missions. |
| `builder` | yes | The builder's ES module, relative to the pack. |
| `schema` | yes | The JSON Schema of `spec_schema`. |
| `framework_image` | no | Where to get the framework. Paddock only shows it; it never installs anything on a drone. |
| `license`, `homepage` | yes, no | SPDX identifier; where to read more. |

### Spec rules

Every spec, whatever its mission type, follows these rules, so the host can handle any spec without knowing its content.

| Rule | Why |
| --- | --- |
| A top-level `schema` string, `name/major` | the host and the drone compare it before reading anything else (today's rule) |
| A top-level `mission_id` string | `LoadMission` returns it, `MissionStatus` and `ListMissions` show it |
| Positions in WGS84 as `[lat, lon]` or `[lat, lon, altitude_m]`, never in a local frame | the drone projects around its own EKF origin, which the builder does not know (today's rule for `ergodic/3`) |
| SI units, named in the key: `_m`, `_s`, `_mps`, `_deg` | a reader never guesses a unit |
| Altitudes above the takeoff point unless a key says otherwise | the supervisor's frame |
| No field outside the schema | `additionalProperties: false`, so a typo is an error rather than a silently ignored field |

The **major** in `name/major` changes when a framework of the new major would refuse an old spec, or would read it differently. Adding an optional field with a default that keeps the old behaviour is not a major change. A framework advertises exactly one schema. A builder writes exactly one, and may read older ones (`reads`) and upgrade them, as the ergodic builder reads `ergodic/2` today.

### Builder API, version 1

A builder is an ES module with two exports. This is a design to start from, not a final interface.

```ts
// builder/src/index.ts: what a pack exports.
import type { BuilderHost, Builder, Spec } from "@mullet/paddock-builder-api";

export const manifest = { id: "coverage", paddockApi: 1 } as const;   // must agree with pack.json

export function mount(host: BuilderHost, panel: HTMLElement): Builder {
  // Render the panel (React, Svelte or plain DOM), add map layers, listen to the map.
  return {
    getState: () => state,                 // serializable: the host keeps undo with it
    setState: (next) => { /* redraw */ },  // undo, redo, and restoring after a page switch
    getSpec: () => ({ spec, warnings }),   // or { error: "Draw the area first" }
    loadSpec: (spec: Spec) => { /* open a file or a stored mission */ },
    unmount: () => { /* remove DOM listeners; the host removes map layers */ },
  };
}
```

```ts
// @mullet/paddock-builder-api: what the host provides.
export interface BuilderHost {
  readonly apiVersion: 1;
  readonly map: maplibregl.Map;     // the shell's map, shared with the Fly page
  readonly maplibre: typeof maplibregl;   // the host's copy: a pack never bundles its own
  readonly layerPrefix: string;     // "pack:coverage:"; layers and sources must use it
  readonly drone: DroneStatus | null;     // null when planning offline
  readonly anchor: LatLon;          // the local frame's origin: the drone, or the map centre

  geo: {                            // PX4's azimuthal-equidistant projection (geo.ts)
    toLocal(point: LatLon, anchor?: LatLon): NorthEast;
    toLatLon(point: NorthEast, anchor?: LatLon): LatLon;
  };
  view: {
    mode(): "2d" | "3d";
    onChange(listener: (mode: "2d" | "3d") => void): () => void;
    project(point: LatLon, altitudeM: number): { x: number; y: number } | null;  // for 3D handles
  };
  buildings(area: LatLon[]): { outline: LatLon[]; heightM: number }[];  // from the visible tiles
  storedMissions(): Promise<{ name: string; spec: Spec }[]>;   // ListMissions, for this pack
  changed(): void;                  // a user edit finished: the host snapshots undo, re-checks the spec
  notify(level: "info" | "warning" | "error", message: string): void;
}
```

The design choices in it:

| Choice | Instead of | Why |
| --- | --- | --- |
| The builder hands out its whole state; the host keeps the history | each builder writing undo, as `draftStore.ts` does today | undo, redo, Ctrl+Z and surviving a page switch come free; a builder calls `changed()` at the end of a drag, so a drag is one undo step |
| Layer ids carry the `layerPrefix`; the host removes them on unmount | a wrapper around every MapLibre call | a builder that forgets to clean up cannot leave layers behind on the Fly page |
| `maplibre` comes from the host | each pack bundling MapLibre | one copy, one WebGL context, one worker, and the map object is the same class |
| `view.project` for points above the ground | reading `map._camera.transform`, as `useHeightHandles.ts` does today | MapLibre projects nothing above the ground in its public API; the host does it once, in one place that knows the internals |
| A raw `maplibregl.Map` | a narrower drawing API | the ergodic builder needs custom layers and pointer handling; a narrower API is safer but would take months to make expressive enough |
| The panel is a plain `HTMLElement` | requiring React | a pack can use any framework, or none |

A builder looks native by using the CSS custom properties in Paddock's `tokens.css` (colours, sizes, fonts), which the host exposes under a documented prefix. The contrast and target-size floors written there apply to packs too.

### Two kinds of builder

| | Code builder | Declarative builder (later) |
| --- | --- | --- |
| What the pack ships | a JS bundle using the API above | only the JSON Schema, with geo annotations such as `"x-geo": "polygon"` |
| What Paddock does | mounts it | generates the panel: draw this polygon, fill in these fields |
| Fits | rich editors: ergodic densities, 3D gizmos | coverage, waypoints, orbits, simple surveys |
| What the pack author writes | a frontend project | no UI code |

Code builders come first, because the ergodic builder needs one. Declarative builders come only if outside authors ask for them. The schema annotations are reserved now, so adding them later breaks nothing.

### How Paddock loads packs

```mermaid
flowchart LR
    dir["packs directory<br/>~/.local/share/mullet-paddock/packs/ID/"] --> gw["gateway<br/>GET /api/packs<br/>GET /packs/ID/..."]
    builtin["packs built into Paddock"] --> gw
    gw --> ui["Plan page<br/>import /packs/ID/builder.js"]
    ui --> picker["framework picker<br/>greys out what the drone does not run"]
```

- **Installing** a pack means unpacking its release into the packs directory, by hand or with a command (`paddock pack install <url or file>`). Paddock never installs or starts anything on a drone; the framework is deployed on the Orin the way frameworks are today ([Running a framework](../on-field/frameworks.md)).
- **Listing.** The gateway reads every `pack.json` and serves the list at `GET /api/packs`, and the pack files under `/packs/<id>/`, on the same origin as the UI.
- **Loading.** The Plan page imports the builder with a dynamic `import()` only when the operator opens it. A pack whose `paddock_api` the host does not support is listed but greyed out, and its tooltip says why.
- **Availability** keeps today's rule from `frameworkAvailability`: with a target drone, a pack is usable only if the drone advertises its `id` at its `spec_schema`. Offline, every pack is usable.
- **Version support.** Paddock supports the current `paddock_api` and the one before it, so a pack has a full release cycle to move.

### Framework SDK

`ergodic_mppi`'s `mission_node.py` (536 lines) mixes two kinds of code. About half is the contract and would be the same in every framework. The other half is the ergodic controller.

| Generic: moves into the SDK | Specific: stays in the framework |
| --- | --- |
| Wait for this drone's heartbeat, then wire the command publisher, the `hold` client and the PX4 position from the paths it carries | The self-test |
| Serve `<namespace>/mission/<framework>/load` and `/list` | Compiling a spec into a mission |
| The state machine: `EMPTY`, `PREPARING`, `READY`, `RUNNING`, `PAUSED` from the heartbeat's `MISSION`, `DONE`, `FAULT` | The preflight's checks |
| The common load refusals: a preflight running, the drone in `MISSION`, no position, no global origin | The start gate |
| The mission library: store each accepted spec, list them newest first | One control step |
| Publish `MissionStatus` at 2 Hz; call `hold` on `DONE` and `FAULT` | |
| Abort when PX4 moves its EKF origin mid-mission | |

With the SDK, a framework is a subclass that fills in five methods:

```python
from mullet_mission_sdk import Framework, Refused, Command

class Coverage(Framework):
    name = "coverage"
    schema = "coverage/1"
    rate_hz = 20.0

    def compile(self, spec: dict, origin: tuple[float, float]) -> Mission:
        """Validate and convert the spec, in the drone's local frame. Raise Refused(reason)."""

    def preflight(self, mission: Mission) -> list[str]:
        """Run the checks, slow ones included. Return "<check>: ok" or "<check>: FAIL <reason>"."""

    def start(self, mission: Mission, state: VehicleState) -> str | None:
        """Called on every entry into MISSION. Return a reason to refuse, or None."""

    def step(self, mission: Mission, state: VehicleState) -> Command | None:
        """One control step. Return the command, or None when the mission is done."""

    def progress(self, mission: Mission) -> float:
        """Fraction completed, from 0 to 1."""
```

The SDK is extracted from `ergodic_mppi`, and `ergodic_mppi` is then the first framework to use it. That keeps the SDK honest, because it is never a design that no real framework runs on. A C++ SDK can follow if a pack needs one.

### Conformance test

A pack is conforming when its framework passes this test against `mullet-sim`. Each row is one automated check.

| Rule | How it is checked |
| --- | --- |
| Publishes `MissionStatus` at 2 Hz with `drone_id`, `framework`, `spec_schema` and both service paths | subscribe for 10 s; count, and check the fields |
| `framework` and `spec_schema` match `pack.json` | compare |
| Accepts every spec in `examples/`, and reaches `READY` | load each one |
| Refuses a spec that fails the schema, with a reason | load a mutated example |
| Refuses a load while `RUNNING` | load during a mission |
| Never `READY` → `RUNNING` without the supervisor entering `MISSION` | watch the states around `start_mission` |
| Goes `PAUSED` when the supervisor leaves `MISSION`, and resumes | call `hold`, then `start_mission` |
| Streams `MissionCommand` on the drone's command topic, at the rate it declares, only in `MISSION` | listen in each state |
| Never publishes to `/fmu/in/*` | the DDS graph: no writer from the framework's participant on those topics |
| Calls `hold` on `DONE` | the supervisor leaves `MISSION` without the 2 s timeout |
| Lists every accepted spec in `ListMissions`, newest first | call it after the loads above |
| The builder writes specs that pass the schema, and reads back every example unchanged | a headless browser test in the pack's CI |

The test runs in the pack's own CI with the simulator, so a pack can show a "conforms to version N" badge that someone checked, not just claimed.

### Example: the coverage pack

The first pack written only from the template, and the simplest useful mission: fly parallel lines over a polygon.

```json
{
  "schema": "coverage/1",
  "mission_id": "north-field",
  "area": [[45.40612, 11.87731], [45.40655, 11.87802], [45.40598, 11.87861], [45.40561, 11.87790]],
  "altitude_m": 8.0,
  "line_spacing_m": 4.0,
  "heading_deg": 30.0,
  "speed_mps": 2.0,
  "turn": "stop"
}
```

- **Builder:** draw the polygon, which can reuse the shape tools extracted from the ergodic builder. Set the spacing and the heading, and preview the lines on the map. About 500 lines.
- **Framework:** compile the polygon into lines in the local frame, then stream `TRAJECTORY` commands along them at `speed_mps`. Preflight: the area is closed and simple, the lines fit inside the supervisor's clamps, and the altitude is under the ceiling. About 300 lines on the SDK.

If writing it needs any change to Paddock, the builder API is missing something: fix the API, not the pack.

### What we publish

| Deliverable | What it is | License |
| --- | --- | --- |
| The standard | this page, grown into a versioned spec: framework rules, spec rules, builder API, manifest, conformance | open |
| `@mullet/paddock-builder-api` | the TypeScript types of the builder API, published to npm | open |
| `mission-pack-template` | a pack that draws a polygon and flies its outline | open |
| `mission-pack-sdk` | the framework base class and the conformance test | open |
| Coverage pack | the reference pack | open |
| Waypoints, orbit inspection packs | small examples for common missions | open |
| Ergodic MPPI pack | today's builder and framework, moved into one pack (`ergodic_mppi` is already MIT) | to decide |
| Multi-drone coverage control | a Voronoi or Lloyd partition over the fleet | later: needs `robots: "multi"` |

Paddock itself has no `LICENSE` file today. Publishing a standard that Paddock hosts needs one, decided before milestone 6.

### Changing the standard

The standard has its own version, separate from Paddock's. A change is a pull request to this page that says which version it targets. A change that breaks packs (a removed field, a changed meaning) raises the major and ships in Paddock alongside the previous major for one release. Additions do not raise it.

## Inputs and outputs

| Direction | Data | Type |
| --- | --- | --- |
| reads (gateway) | installed packs | a directory of `pack.json` files and their bundles |
| serves (gateway) | the pack list and files | `GET /api/packs`, `GET /packs/<id>/...` |
| reads (builder) | the map, the target drone, buildings, stored missions | `BuilderHost` |
| writes (builder) | the spec | JSON valid against the pack's schema |
| writes (Paddock) | `LoadMission(spec_json)` | unchanged |
| reads (framework) | the heartbeat, PX4's local position | unchanged |
| writes (framework) | `MissionStatus`, `MissionCommand` | unchanged |

## Contract changes

- New: the builder API, version 1, and its npm package.
- New: `pack.json`, the spec rules, and a JSON Schema per spec schema.
- New in the gateway: `GET /api/packs` and the `/packs/` file route.
- No change to `MissionStatus`, `LoadMission`, `ListMissions` or `MissionCommand`.
- Possibly, for multi-drone packs: a way to start several drones' missions together. Today `start_mission` is per drone.

## Milestones

Effort figures are guesses for one person who knows the stack.

| # | Milestone | Done when | Effort |
| --- | --- | --- | --- |
| 1 | **Write the standard** | this page has the spec rules, the builder API and `pack.json`, reviewed | 3 days |
| 2 | **Builder API in-tree** | the ergodic builder runs behind the API inside Paddock with no change in behaviour; nothing outside `ergodic/` imports from it | 2 weeks |
| 3 | **Load at runtime** | the gateway serves packs; the ergodic builder is a bundle loaded from the packs directory | 1 week |
| 4 | **Ergodic as a pack** | `ergodic_mppi` holds the builder, the schema, the examples and the shared constants; Paddock contains no ergodic code | 1 week |
| 5 | **SDK and conformance** | the framework base class and the test; `ergodic_mppi` runs on the SDK and passes the test | 2 weeks |
| 6 | **Coverage pack from the template** | written with no change to Paddock; flown in SITL and in the field | 1–2 weeks |
| 7 | **Publish** | licenses, public repositories, the npm package, a page per pack under [Frameworks](../frameworks/index.md) | 3 days |

Milestone 2 is the important one. Moving the existing builder behind the API, with its tests still passing, proves the API can express a real, demanding builder before anyone outside builds on it.

## Done when

- Someone with no commit rights to `mullet-paddock` copies the template, writes a pack, installs it in Paddock, plans a mission, deploys it and flies it in SITL, and the conformance test passes.
- Paddock's source contains no mission-specific code: `grep -ri ergodic frontend/src` finds nothing outside tests of the pack loader.
- The ergodic mission flies exactly as it does today, now from its pack. The ergodic fixtures (`paddock_3d_spec.json` and the rest) still produce the same specs.
- The coverage pack was written without changing Paddock.

## Starting points

- [Frameworks](../frameworks/index.md): the drone half, already written.
- `mullet-paddock/frontend/src/features/missions/frameworks.ts`: today's registry and availability rule, to keep.
- `mullet-paddock/frontend/src/components/missions/MissionBuilderPage.tsx`: where the host and the builder meet today.
- `mullet-paddock/frontend/src/components/missions/ergodic/` and `features/missions/ergodic/`: what the API must be able to express. In particular `useHeightHandles.ts` (3D handles through MapLibre internals), `draftStore.ts` (undo), `buildings.ts` (buildings from tiles) and `spec.ts` (`toSpec` and `fromSpec`).
- `ergodic_mppi/ros2/ergodic_mission/ergodic_mission/mission_node.py`: the source of the framework SDK.
- Extension systems to learn from: VS Code (manifest, activation on demand, a versioned API), Grafana panel plugins (plugins that draw into a host's layout), QGroundControl's planners (built in: the thing this project avoids), and JSON Schema with `x-` keywords for the declarative builders.

## Open questions

### Decisions

- **Trust.** A code builder runs with Paddock's privileges, in the page that can command the fleet. Is "install only packs you trust", as with VS Code extensions, enough? The alternative is a sandboxed iframe that talks to the host by messages. It is much safer, but an iframe cannot share the MapLibre map, so the API would grow into a remote drawing API. The design above assumes trust. Write that down as part of the standard, and show the operator where a pack came from before it loads.
- **Where builders come from.** From the laptop's packs directory, or from the drone? If `MissionStatus` advertised where to fetch the builder, the builder and the framework could never disagree on a version. But offline planning would need a cached copy, and the laptop would run code that a drone sent. Start with the packs directory, and keep the field free in `MissionStatus` for later.
- **Multi-drone missions.** Coverage control over the fleet needs one builder to write one spec per drone, and the host to deploy and start them together. Reserve `robots: "multi"` and `getSpec()` returning a spec per drone in version 1, even if nothing uses them yet.
- **Raw map or narrower API.** Giving builders the raw MapLibre map ties every pack to MapLibre's major version. A MapLibre major upgrade then becomes a standard major. Accept that, or invest in a narrower layer API later?
- **What stays closed.** Is the ergodic pack open, or the product, with coverage and waypoints as the open examples?
- **Name.** "Mission packs" is a working name. The standard, the SDK and the npm scope need final names before milestone 7.

### Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The API cannot express the ergodic builder without leaking Paddock internals | the API is wrong from the start | milestone 2 moves the real builder first; whatever it needs goes into the API, documented |
| Packs break on every Paddock release | authors give up | one `paddock_api` per standard major; Paddock supports two at once |
| A careless pack leaves layers or listeners behind | a confusing Fly page | the layer prefix, removed by the host; the conformance test mounts and unmounts each builder |
| A malicious pack | the fleet is commanded by a stranger's code | the trust decision above; packs show their source; the safety boundary on the drone (the supervisor and the RC kill switch) is unchanged |
| The standard grows faster than real packs need | an empty spec nobody implements | every addition comes with a pack that uses it |

### Order with the desktop app

This project and the [Paddock desktop app](paddock-desktop.md) are independent. Packs built in the web app carry over unchanged, because the desktop app serves the same frontend from the same kind of gateway. The one shared piece is the `/packs/` route, which both gateways must serve.
