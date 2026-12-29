# Duetto: language-driven missions

!!! info "Thesis guideline"
    This page is a guide for an MSc thesis, not a specification. It describes where to go, the order that works, and where to look things up. The method, the models and the details are yours to choose. Everything happens in simulation: there is no real flight in this thesis.

A first version runs in simulation: see [how the Duetto demo works](duetto-demo.md).

## The idea

Duetto, short for Mullet Duetto, is a duet between the Mullet stack and the operator.

The operator types a short task, such as "take off and fly to the red box". Duetto looks at the drone's camera, understands the task, turns it into a plan of simple steps the drone already knows how to do, shows the plan, and flies it in the simulator once the operator says yes.

The language model plans; it never flies. Every motion goes through skills that are ordinary code, and through the supervisor that already guards every Mullet flight.

## Why, and where it leads

Robots are moving toward vision-language-action models (VLAs): one model that sees, reads an instruction and moves the robot. On a drone, that model would send the setpoints. A drone has no pose it can rest in, so a wrong setpoint is altitude, speed and distance at once, and the recovery has to work when the model is wrong. The bounds that make a flight recoverable are already code. The [supervisor](../stack/core.md) limits speed and how far a setpoint may lead the drone, and it holds when commands stop. PX4 keeps the failsafes, and the pilot keeps the kill switch ([Safety rules](../concepts/architecture.md#safety-rules)). An end-to-end VLA would have to carry those bounds in its weights. Duetto leaves them in the supervisor and in PX4, on the path of every command.

Google DeepMind's [Gemini Robotics](https://deepmind.google/models/gemini-robotics/) splits the job in two:

- an **embodied reasoning model** ([Gemini Robotics-ER](https://ai.google.dev/gemini-api/docs/robotics-overview)) looks at the scene, points at objects, plans the steps and calls tools;
- a **VLA** turns each step into motion.

Duetto is the first of those blocks for our drones. The model sees, plans and calls skills. The skills stay hand-written: take off, fly to a point, turn, find an object. Each one reaches the drone only through the supervisor, the same path as every other Mullet flight. The checker and the operator's confirmation sit in front of that path, and they are code too. A later thesis can replace one skill with a learned policy and keep the rest. The policy ends at the skill call: it gets no way to publish a setpoint, and the supervisor and PX4 stay as they are. Duetto records every run it flies, so the data for that policy is already there.

```mermaid
flowchart LR
    subgraph now["This thesis"]
        er["Reasoning model<br/>sees, plans, calls skills"] --> sk["Hand-written skills<br/>goto, turn, find, ..."]
    end
    subgraph later["Later theses"]
        er2["Same reasoning model"] --> vla["Learned skill<br/>trained on the recorded runs"]
    end
    sk --> sup["Supervisor and PX4<br/>limits, hold, failsafes"]
    vla --> sup
    now -. "recorded runs" .-> later
```

## Overview

The loop, from the operator's point of view:

```mermaid
flowchart LR
    op(["Operator types a task"]) --> plan["Planner<br/>language / vision model"]
    plan -->|"plan (JSON)"| check["Checker<br/>skills, limits, geofence"]
    check --> confirm{"Operator<br/>confirms?"}
    confirm -->|"yes"| exe["Executor<br/>one step at a time"]
    exe --> sim[("mullet-sim<br/>PX4 SITL + Gazebo")]
    sim -->|"camera image"| plan
    exe --> log["Run recorder"]
```

How the executor reaches the simulated drone:

```mermaid
flowchart LR
    exe["Executor"] -->|"takeoff, land, hold"| core["mullet_core<br/>supervisor"]
    exe -->|"goto, turn"| goto["goto framework<br/>(new)"]
    goto -->|"MissionCommand"| core
    core --> px4["PX4 SITL"]
    cam["Depth camera<br/>(Gazebo)"] -->|"image, depth"| find["find(object)"]
    find -->|"3D point"| exe
```

Two things are new on the drone side: a test world with objects in it, and a small mission framework that flies to a point. Everything else on the drone side already exists. The ground side is the thesis.

## The stack you build on

Read these before writing code. They take a day and save a month.

| Page | Why you need it |
| --- | --- |
| [Architecture](../concepts/architecture.md) | How the pieces fit together |
| [Conventions](../concepts/conventions.md) | Frames (NED versus ENU), units, drone names, ROS domain |
| [mullet-sim](../stack/sitl.md) | The simulator: PX4 SITL, Gazebo and `mullet_core` in one container |
| [mullet-interfaces](../stack/interfaces.md) | The actions, services and messages you will call |
| [mullet-core](../stack/core.md) | The supervisor, its states, and [how it forwards mission commands](../stack/core.md#mission-command-modes) |
| [Frameworks](../frameworks/index.md) | The contract a mission framework follows: you write one |
| [Ergodic MPPI](../frameworks/ergodic-mppi.md) | The working framework to copy the structure from |
| [Paddock](../stack/paddock.md), [using Paddock](../on-field/paddock.md) | The operator UI: useful to fly by hand and watch what Duetto does |

## What you build

### 1. A test world

The PX4 worlds are almost empty. Make one Gazebo world with a handful of objects that are easy to tell apart: boxes of different colours, a cone, a car, a person, a landing pad. Models are on [Gazebo Fuel](https://app.gazebosim.org/fuel), or a coloured box is a few lines of SDF.

You place the objects yourself, so you know where each one is. That is what lets you check, at the end of a run, whether the drone went to the right one.

Fly the `gz_x500_depth` drone: an X500 with a front depth camera, close to the RealSense on our real drones ([vehicles and worlds](https://github.com/skymule-ai/mullet-sim/blob/main/docs/vehicles.md)).

### 2. The camera in ROS 2

Gazebo publishes the camera on its own transport. [`ros_gz_bridge`](https://github.com/gazebosim/ros_gz) republishes it in ROS 2:

```bash
gz topic -l | grep -i camera      # find the image, depth and camera_info topics
ros2 run ros_gz_bridge parameter_bridge \
  <image_topic>@sensor_msgs/msg/Image[gz.msgs.Image \
  <depth_topic>@sensor_msgs/msg/Image[gz.msgs.Image \
  <info_topic>@sensor_msgs/msg/CameraInfo[gz.msgs.CameraInfo
```

The sim image may not include the bridge yet: add `ros-jazzy-ros-gz-bridge` to `image/additional-packages.list` in mullet-sim, or run it in its own container. Check the result in [Foxglove](https://foxglove.dev/) or `rqt_image_view`.

### 3. A goto framework

A mission framework that flies in a straight line to a point and stops there, with a heading. It follows the [framework contract](../frameworks/index.md): it serves `LoadMission` with a spec such as `goto/1` (target point, yaw, speed), streams `MissionCommand` in `TRAJECTORY_3D` mode, and reports `DONE` when it arrives. It does not avoid obstacles: the test world keeps the paths clear.

Copy the node structure, the status reporting and the SITL test script from [ergodic_mppi](https://github.com/skymule-ai/ergodic_mppi). Keep the trajectory smooth (accelerate, cruise, slow down) and the speed modest: these drones track straight lines well and tight curves poorly.

### 4. Skills

A skill is a Python function the executor can call. Start with these:

| Skill | What it does | Built on |
| --- | --- | --- |
| `takeoff(alt)` | Take off and hold | `Takeoff` action |
| `land()` | Land where it is | `Land` action |
| `hold()` | Stop and hover | `hold` service |
| `goto(target, offset)` | Fly to a point, or to `offset` metres short of it | your goto framework |
| `turn(yaw)` | Turn on the spot | `goto` to the current position |
| `find(object)` | Return the object's position, or "not seen" | vision model and depth (below) |
| `search(object)` | Turn in steps and `find` until the object is seen | `turn` and `find` |

Add a skill only when a task needs one.

### 5. The planner

The planner receives the task, the list of skills and, from level L2 on, the camera image. It answers with a plan in JSON:

```json
{
  "task": "take off and land next to the red box",
  "steps": [
    {"skill": "takeoff", "alt": 5},
    {"skill": "find", "object": "red box", "as": "box"},
    {"skill": "goto", "target": "box", "offset": 2},
    {"skill": "land"}
  ]
}
```

Make the model answer in this format every time. [Ollama](https://ollama.com/blog/structured-outputs) and [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md) can force the output to match a JSON schema. A short prompt with the skill list and two or three example plans goes a long way.

Run the models locally on a laptop with a GPU. Start with [Ollama](https://ollama.com/): it runs most of the models below with one command.

| Use | Models to try |
| --- | --- |
| Text only (levels L0, L1) | [gpt-oss-20b](https://github.com/openai/gpt-oss), [Qwen3](https://github.com/QwenLM/Qwen3), [Gemma 3](https://ai.google.dev/gemma) |
| With images (levels L2, L3) | [Gemma 3](https://ai.google.dev/gemma), [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL), [Molmo](https://molmo.allenai.org/) (trained to point at things) |
| Reference, through an API | [Gemini Robotics-ER](https://ai.google.dev/gemini-api/docs/robotics-overview): the model the idea comes from |

### 6. The checker and the confirmation

Before the operator sees a plan, the checker rejects anything that is not safe or not possible: an unknown skill, a missing argument, an altitude outside the limits, a target outside the test area. A rejected plan goes back to the operator with the reason.

The confirmation can be a line in the terminal: print the plan, ask `y/n`. A text box in Paddock is a nice extra once everything else works.

### 7. The executor

The executor runs the confirmed plan one step at a time, waits for each to finish, and keeps the objects `find` returned (`"as": "box"`) for later steps. If a step fails, it calls `hold()`, reports what happened, and stops. It does not make up a new plan by itself: a new plan needs a new confirmation.

### 8. From a pointed pixel to a point in the world

`find` asks the vision model where the object is in the image. The model answers with a pixel \((u, v)\), or a box whose centre you take. Read the depth \(d\) at that pixel and back-project it with the camera intrinsics from `CameraInfo`:

\[
x = \frac{(u - c_x)\, d}{f_x}, \qquad y = \frac{(v - c_y)\, d}{f_y}, \qquad z = d
\]

That point is in the camera's optical frame (x right, y down, z forward). Move it to the drone's body frame with the camera mount from the model's SDF, then to the world with the drone's pose. Most bugs in this thesis will be frame bugs: plot the point on top of the scene and check it lands on the object. See [Conventions](../concepts/conventions.md#coordinate-frames) for NED and ENU.

### 9. The run recorder

Record every run, good or bad: the task, the plan, the camera frames, the drone's trajectory, and whether it worked. A `ros2 bag` plus a small JSON file per run is enough. This is the data a later VLA thesis will train on. [LeRobot](https://github.com/huggingface/lerobot)'s dataset format is a good target to convert to at the end, but it is not required.

## Tasks, from easy to hard

Climb one level at a time. Each level that works is a result you can write about.

| Level | What the drone gets | Example tasks |
| --- | --- | --- |
| **L0: words only** | the task, nothing else | "take off to 5 m", "fly 10 m north and come back", "go up 3 m, then land" |
| **L1: a list of objects** | the task and the objects' names and positions, read from the world file | "fly to the red box", "go to the object closest to the car" |
| **L2: the camera** | the task and the camera image; positions come from `find` | "fly to the red box", "land next to the cone" |
| **L3: relations and searching** | as L2 | "go to the box left of the car", "find the person", "visit the red box, then the blue one" |
| **Extra** | as L2 | "circle the cone" (a new `orbit` skill), a task typed in Paddock |

L1 separates the reasoning from the seeing: if a task works in L1 and fails in L2, the problem is perception, not planning.

## A suggested path

Times are rough, for a six-month thesis.

1. **Fly the simulator by hand** (2–3 weeks). Run mullet-sim, take off and land from Paddock and from the command line, call the actions and services from a Python script. Read the ergodic framework's code.
2. **Build the world and the camera** (2–3 weeks). The test world, the bridge, images and depth visible in Foxglove.
3. **Fly hand-written plans** (about 4 weeks). The goto framework, the skills and the executor. Write plans by hand in JSON and fly them. At the end, L0 tasks work without any model.
4. **Add the language model** (3–4 weeks). Planner, checker, confirmation. L0 and L1 tasks from typed text.
5. **Add the vision model** (4–5 weeks). `find`, then L2 tasks. Compare two or three vision models.
6. **Go further and write** (the rest). L3 tasks, the run recorder in good shape, the write-up.

## How to tell it works

Keep a list of tasks for each level and run them from time to time, with different models. For each run, note whether the drone did what was asked and, if not, why:

- the plan was wrong;
- the plan was right but `find` picked the wrong object or missed it;
- the right object, but the position was off;
- the flight itself failed.

A table of these per level and per model, and a few videos of good and bad runs, are the heart of the results. The point is to understand where it breaks, not to chase a score.

## Rules that do not bend

1. The model never sends anything to the drone directly: only the executor calls skills.
2. Nothing flies without the operator's yes.
3. Any failure ends in `hold()`.
4. The supervisor and PX4 stay untouched: the [framework contract](../frameworks/index.md) is the only way in.

## Contract changes

None in mullet-interfaces or the supervisor. New: a test world and possibly the ROS-Gazebo bridge in mullet-sim, and the `goto/1` spec in the new framework.

## Resources

**Mullet**

- [mullet-sim](https://github.com/skymule-ai/mullet-sim), [mullet-interfaces](https://github.com/skymule-ai/mullet-interfaces), [mullet-core](https://github.com/skymule-ai/mullet-core), [mullet-paddock](https://github.com/skymule-ai/mullet-paddock), [ergodic_mppi](https://github.com/skymule-ai/ergodic_mppi)
- [Glossary](../concepts/glossary.md), when a word in this wiki is unclear

**Simulation and ROS 2**

- [PX4 Gazebo simulation](https://docs.px4.io/main/en/sim_gazebo_gz/)
- [ros_gz](https://github.com/gazebosim/ros_gz): the bridge between Gazebo and ROS 2
- [Gazebo Fuel](https://app.gazebosim.org/fuel): ready-made models for the test world
- [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/)
- [Foxglove](https://foxglove.dev/): look at images, point clouds and bags

**Models and how to run them**

- [Ollama](https://ollama.com/) and its [structured outputs](https://ollama.com/blog/structured-outputs); [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [gpt-oss](https://github.com/openai/gpt-oss), [Qwen3](https://github.com/QwenLM/Qwen3), [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL), [Gemma 3](https://ai.google.dev/gemma), [Molmo](https://molmo.allenai.org/)
- [Gemini Robotics-ER](https://ai.google.dev/gemini-api/docs/robotics-overview): pointing, boxes and planning, through the Gemini API
- If a vision model points poorly, an open-vocabulary detector can do `find` instead: [Grounding DINO](https://github.com/IDEA-Research/GroundingDINO), [OWLv2](https://huggingface.co/docs/transformers/model_doc/owlv2)

**Background reading**

- SayCan: [Do As I Can, Not As I Say](https://say-can.github.io/), the original "language model picks skills" paper
- [Code as Policies](https://code-as-policies.github.io/): the model writes the plan as code
- [Gemini Robotics 1.5](https://arxiv.org/abs/2510.03342): the reasoning model plus VLA split this thesis follows
- Where VLAs come from: [RT-2](https://robotics-transformer2.github.io/), [OpenVLA](https://openvla.github.io/), [π0](https://arxiv.org/abs/2410.24164), [Open X-Embodiment](https://robotics-transformer-x.github.io/)
- [LeRobot](https://github.com/huggingface/lerobot): datasets and training code for robot policies

## Open questions

- Does the planner see one image, or a few taken while turning?
- When two objects match the task, does Duetto ask the operator or pick one and say so?
- Is one model enough for planning and pointing, or is a text model plus a vision model better?
- Can the planner look again after a step and correct the plan, with a new confirmation each time?

## After this thesis

- A real flight, with the same skills, on a drone with the RealSense.
- The [obstacle-aware planner](obstacle-aware-planner.md) behind `goto`, so the paths no longer need to be clear.
- A learned skill, trained on the recorded runs, in place of one hand-written skill.
