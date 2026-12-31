# mullet-duetto

mullet-duetto lets an operator fly a few drones by writing what they want. A request such as "find the emergency exit, and land one drone near it" goes from the chat in Paddock to a vision-language model (VLM). The model asks for tools, and ordinary code checks each request, asks the operator, and flies. It works in simulation only.

Repository: [skymule-ai/mullet-duetto](https://github.com/skymule-ai/mullet-duetto)

!!! tip "See it work"
    [How the Duetto demo works](../projects/duetto-demo.md) has an interactive diagram of every step from a sentence to a flight, with turns to replay.

## What it provides

| Part | What it does |
| --- | --- |
| Chat server | Keeps the conversation, shows what the model does, and asks for approval: every flight, a whole plan once, or only risky moves |
| Tools | What the model may ask for: look for objects, take off, go to a place or an object, turn, land, return, hold |
| MCP server | Offers the same tools to a program such as Claude Code, whose model then plans. Every flight is still asked |
| Checker | Refuses a flight that leaves the site or crosses another drone, before the operator is asked and again before the flight |
| Detector | Finds objects in a picture (OWLv2), and turns each into a position in metres with the depth image |
| `goto` framework | Flies a drone along a route through [mullet-core](core.md), like any other [framework](../frameworks/index.md) |

The model never sends anything to a drone, and Stop holds every drone without going through the model.

## What it connects to

- [mullet-paddock](paddock.md) shows the chat beside the map, and its gateway carries every command.
- [mullet-sim](sitl.md) runs the drones, with a camera on each, on ROS 2 domain 42.
- A model server with an OpenAI-compatible API runs the VLM.

## Set it up

Everything to set for one place is in one file, `config/<place>.toml`: the place, its drones, distances, timeouts, detector and addresses, each with a line that explains it. `make up SITE=<place>` starts the simulator, the chat and the detector from it. A value that is missing or unsafe stops the start and is named.

The repository's README has the commands to start it. The idea behind it, and what comes next, is on the [project page](../projects/duetto.md).
