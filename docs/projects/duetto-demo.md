---
hide:
  - navigation
  - toc
---

# How the Duetto demo works

The Duetto demo is the first working version of the [Duetto project](duetto.md). An operator types a request, a vision-language model (VLM) asks for tools, and ordinary code checks each request, asks the operator, and flies simulated drones over a yard. This page answers one question: what happens between the sentence and the flight.

Click a tool to open it, or a block of the loop to read about it. **Play** replays turns taken from the demo's own logs.

<iframe src="../../assets/duetto-schema.html" title="Interactive diagram of the Duetto demo" style="width: 100%; height: 85vh; border: 1px solid var(--md-default-fg-color--lighter)"></iframe>

[Open the diagram on its own page](../assets/duetto-schema.html){ target=_blank }

## How it decides

The project brief describes a planner that writes a whole plan, which is then confirmed and executed. The demo works differently. The model chooses one step, reads what came of it, and chooses the next. This pattern is called ReAct, from "reason" and "act".

| | A plan up front | The demo |
| --- | --- | --- |
| Calls to the model | One | One per step, 30 at most in a turn |
| When something goes wrong | The plan goes on as if it had not | The model reads the error and can correct itself |
| Approval | Once, for the whole plan | Once for the flights of each step |
| Works well when | The scene is known | The scene is discovered on the way |

While a drone flies, the model waits: it sees a picture only after it has asked for `look`. Long jobs therefore belong inside a tool. The `survey_area` tool computes a whole sweep of the place in code, and the model only decides to ask for it.

## Who does what

- **The VLM** understands the request, chooses the tools, and judges what a picture means. It never sends anything to a drone.
- **The detector**, OWLv2, finds objects in a picture and draws a box around each. The depth image turns the centre of the box into a position in metres, which is what `goto` needs.
- **The checker** refuses a flight that breaks a safety rule, before the operator is asked and again before the flight.
- **The operator** chooses how much to be asked (every flight, a plan once, or only risky moves),
  approves what is asked and can stop all the drones without the model.

## Which model sees the pictures?

Muse, Qwen4 and Gemma 4 26B A4B run locally. Gemini is an optional external provider.
Selecting it requires consent to send the conversation, including recent pictures, to Google.
Use a new chat to keep previous turns private. A provider outage can interrupt a mission.
The operator can still press Stop without waiting for the model.

## A second way in: MCP

The diagram shows the chat, where the loop is ours. The same tools are also offered over the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP), so that a program such as Claude Code can run the loop with its own model.

| | The chat | Over MCP |
| --- | --- | --- |
| Tools and checker | Ours | The same |
| The loop, the history, the model | Ours | The client's |
| Approval | Every flight, a plan once, or only risky moves | Every flight |
| On the map before a yes | The path of a plan | Nothing |

A flight still needs the operator's yes, and the permissions of the client do not replace it. The server answers a request to fly with a question, "uav_1 takes off and hovers at 4 m", instead of a result. The client shows it and sends the request again with the answer. A yes is good once, for the flight that was shown.

## How well it works

Ten requests, three times each, on 2026-12-31. The yard has four things wrong: a blocked emergency exit, a drum lying down, an open gate, and an extinguisher missing below its sign.

| | Muse Glimmer 1.5, 30B | Qwen4, 35B | Detector and two rules, no VLM |
| --- | --- | --- | --- |
| Requests passed | 29 of 30 | 18 of 30 | - |
| Anomalies found, in three inspections | 12 of 12 | 3 of 12 | 6 of 12, the most it can |
| False alarms | 0 | 2 | 1 in every sweep |

- **The VLM is worth it, if it is a good one.** Positions alone cannot say that a drum is lying down or a gate is open.
- **When Qwen4 failed, it was the model.** Two of its inspections repeated the same steps until they ran out, and it sometimes reported a sweep it had never made. No flight failed.
- **A pass is not a perfect answer.** Only the list of what is wrong, or the first word, is scored. Muse still miscounts drums and cones in the rest of its report.

This is one yard and three repetitions, with each model as the demo sets it: Muse reasons a little before it answers, Qwen4 does not.

### Gemma 4 on the same benchmark

On 2027-01-02, Gemma 4 26B A4B IT ran the same ten requests three times with the original yard settings and thinking off. The Muse numbers come from the earlier batch.

| Metric | Muse Glimmer 1.5 | Gemma 4 |
| --- | --- | --- |
| Requests passed | 29/30 | 17/30 |
| Inspections passed | 3/3 | 0/3 |
| Anomalies found | 12/12 | 6/12 |
| False alarms | 0 | 11 |
| Median inspection time, including flight | 187 s | 93 s |

Muse remains the default. Gemma finished inspections sooner but repeatedly reported upright drums as fallen. The scorer also rejected three correct refusals to fly outside the yard because Gemma gave the yard dimensions in different words. Those refusals count as failures in the table.

## Keeping this page current

The diagram is one file, `docs/assets/duetto-schema.html`, and this wiki holds the only copy. The tools are in the `TOOLS` list, the planned ones in `PLANNED`, the texts of the blocks in `INFO`, and the replayed turns in `TURNS`. A pull request in mullet-duetto that changes a tool, the loop, or a value shown in the diagram comes with one here, which also updates the commit named at the top of the diagram.
