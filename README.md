# OpenSenses

> An open protocol for turning things into autonomous smart twins.

## Vision

Look around. A laptop is open. A music app plays somewhere in the background. A watch sits on a wrist, counting heartbeats no one reads. A refrigerator hums in another room. Maybe a dog rests at your feet, wearing a collar that quietly measures its day.

Each of these things is remarkable in its own way. And yet, with very few exceptions, none of them know about each other, what you are doing, or what would help. They wait for input. They respond to commands. They produce data that is dutifully stored and almost never acted on. They are, fundamentally, the same kind of object they were thirty years ago — only faster, prettier, and connected to the internet.

Meanwhile, something extraordinary has happened. Intelligence — once the rarest resource in computing — has become close to abundant. Models that can reason. Agents that can plan. Systems that perceive screens, sound, and physical environments. Tool-use protocols, MCP among them, that finally let machines invoke one another with structure rather than glue code.

Mark Weiser, decades ago, imagined that the most profound technologies would disappear into the fabric of daily life. Doug Engelbart argued that computing existed to augment human capability. The semantic web hoped that machines might one day reason about the structure of the world, not just render it. Each of these visions has remained, in different ways, just out of reach — held back not by ambition but by the cost and rigidity of intelligence itself.

That bottleneck is dissolving.

We now have the raw material to make almost anything intelligent. And yet almost nothing around us behaves intelligently. This document is about that gap.

> **Thesis.** Any thing can be wrapped into an autonomous, contextual participant.

A "thing" is intentionally broad — a desktop application, a browser tab, an IoT device, a wearable, a pet collar, a vehicle, a smart home device, a legacy appliance fitted with the right sensors, even a digital service exposed only through an API. The proposal is that all of these can, in principle, become participants in a shared environment.

When a thing is wrapped, it becomes what we will call a **Smart Twin**: an autonomous, contextual actor that observes its environment, exposes meaningful capabilities, and collaborates with other Smart Twins in service of the humans they belong to.

The shift is subtle but real. Today, software is mostly *operated*. In a world of Smart Twins, software *participates*.

### What this looks like

Imagine settling in for a focus session, and the music in the room shifts on its own — quieter, less lyrical, better suited to what you are actually doing.

Imagine a dog's collar quietly signaling that today's walk has not happened, and a free thirty-minute window appearing on your calendar without your having to ask.

Imagine even an old refrigerator — unintelligent, never designed for any of this — becoming a contributor to your week: noticing what is running low, suggesting what could be cooked tonight, quietly learning the rhythms of a household.

None of this requires any single thing to be brilliant. It requires only that things stop being silos.

## Proposal

OpenSenses proposes a single mechanism: the **Wrapper Agent**. A Wrapper Agent is a small autonomous program that surrounds an existing thing and grants it four capacities — perceive, understand, expose, collaborate.

### Perceive

The Wrapper Agent reaches into whatever signals are available — APIs, UI controls, telemetry, sensors, memory, accessibility layers, screen content, environmental signals — and forms an internal model of the thing and of the context around it.

### Understand

It reasons about what it can do, what would be useful, what other Smart Twins are signaling, and what is aligned with the intent of the human it serves. Perception alone is not enough.

### Expose

It exposes capabilities to the wider environment. For a music player like Spotify or Apple Music, these can be **explicit** — the familiar interface of the underlying app:

```ts
play()
pause()
nextSong()
setVolume()
```

Or they can be **emergent** — higher-order capabilities discovered through reasoning about context:

```ts
playForCurrentContext()
reduceDistractions()
adjustForMood()
```

The most interesting question OpenSenses asks is whether the second kind of capability can be generated, rather than predefined.

### Collaborate

Smart Twins are not islands. They exist in a shared environment where they can react to events, exchange signals, negotiate behavior, and align toward shared goals.

### Scenes

Three brief scenes illustrate what this looks like in motion.

**Spotify as a Smart Twin.** At 19:00, the user opens Google Classroom in a browser. A Wrapper Agent around the browser broadcasts an event into the local environment:

```json
{
  "event": "learning_context_detected",
  "location": "home",
  "time": "19:00",
  "environment": "study"
}
```

The Spotify Smart Twin receives the event, reasons about the current playlist against the inferred context, and transitions to something quieter.

**Max the dog as a Smart Twin.** A `MaxDogWrapper` exposes activity, sleep, heart rate, and stress signals from a smart collar. When Max is anxious during a thunderstorm, the home environment lowers the volume of the television. When Max has not walked in eighteen hours, the calendar Smart Twin finds a thirty-minute window. Max becomes a participant in the household — not a notification, but a contextual actor with standing.

**A legacy refrigerator.** With a smart plug, a temperature probe, and an interior camera, even an unintelligent appliance can become a participant: informing the grocery list, the meal planner, perhaps quietly noticing patterns in how the household actually eats.

### Principles

A few principles seem worth defending from the start.

- **Context over commands.** The unit of interaction shifts from the instruction to the situation.
- **Intelligence over automation.** Not `IF this THEN that`, but *observe, reason, coordinate, act*.
- **Collaboration over isolation.** Value emerges between Smart Twins, not within them.
- **Human alignment first.** Autonomy is a means, never an end.
- **Progressive trust.** Autonomy is earned, not granted by default.
- **Open by default.** The agentic world should not belong to whoever moves first.

### Open questions

This is an early proposal. It does not yet answer:

- How should Smart Twins negotiate when their actions conflict?
- How should permissions and consent be modeled to prevent overreach?
- How should trust evolve so that capable agents earn more autonomy and unreliable ones lose it?
- Can useful capabilities truly emerge from context, or must they always be defined?
- What is the smallest viable protocol that lets Wrapper Agents from different authors interoperate?
- How do we protect users from bad actors who would wrap things in their own interest rather than the user's?

## A possible path

OpenSenses is intentionally protocol-first, not framework-first — the point is that anyone could implement a Wrapper Agent in whatever stack they prefer.

A reasonable starting point would build on top of an existing open-source agentic framework — opencode, or something in the same family — rather than inventing a runtime from scratch. The aim is to let the protocol emerge from real implementations, not to reinvent everything that has already been figured out.

Within such a framework, a Wrapper Agent could be expressed as a small set of Markdown files:

- A **definition file** describing the agent's identity, the thing it wraps, and its operating constraints.
- A set of **skills** — composable units of behavior, some loaded from a shared registry, others built by the agent itself as it learns how to control its host.
- A set of **self-guiding instructions** that shape how the agent reasons about its situation and decides when to act.

Communication with the outside world would happen through familiar channels. **MCP** is the natural fit for exposing capabilities outward and for letting other Smart Twins call into this one. The **Agent Client Protocol** would let Wrapper Agents plug into the broader AI ecosystem — editors, assistants, orchestration layers — without each implementation having to reinvent its own surface.

The interesting work is not in any single one of these pieces. It is in what they make possible together: agents whose definitions are human-readable text, whose skills accrete over time, and whose conversations with one another follow protocols that already exist.

### Adjacent work

OpenSenses arrives into an active field. The **Agent2Agent protocol (A2A)**, now stewarded by the Linux Foundation, standardizes agent-to-agent discovery and messaging. **MCP** and the **Agent Client Protocol** define how agents reach for tools and plug into the wider AI ecosystem. **Ambient agent** frameworks — LangChain's work among them — explore agents that respond to events rather than prompts. The **digital twin** community is itself moving toward AI-driven, multi-agent twins.

OpenSenses is meant to sit on top of this stack rather than against it. Its specific contribution is one of scope and framing: extending these primitives beyond enterprise systems into the full range of things — personal apps, devices, wearables, legacy appliances, even living entities — under a consumer-first, openly defined convention for what it means to participate.

### Status

OpenSenses is currently a high-level proposal. The goal is not to control things; the goal is to help things collaborate.

Contributions, critiques, and alternative perspectives are welcome.
