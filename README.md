# Naftiko Fleet

**Naftiko Fleet** is the agentic capability platform, for trusted business automation. It applies [Spec-Driven Integration](https://shipyard.naftiko.io/ikanos/latest/concepts/spec-driven-integration/) to turn the APIs and data you already have into governed **capabilities** built around agent jobs. It is built on [Ikanos](https://github.com/naftiko/ikanos), the declarative MCP framework, and [Polychro](https://github.com/naftiko/polychro), the agentic spec linter.

> A *fleet* is what you call a group of ships sailing together — here, a group of capabilities running and governed as one.

<img src="https://naftiko.github.io/docs/images/technology/fleet-overview.png" width="700">

## What the Fleet is

The Naftiko Fleet delivers Spec-Driven Integration **end to end**, from authoring a capability to operating and governing it at scale. It is composed of **three product components** that each own one step of the workflow.

 - Crafter is an **extension for VS Code** compatible IDEs to edit Ikanos specs and lint them with Polychro,
 - Warden is a **Backstage integration** to help with cataloguing, scaffolding and delivery of Ikanos capabilities,
 - Skipper is a **Kubernetes integration** to deploy and operate a fleet of capabilities.

## What the Fleet is *not*

- **Not a single monolithic product.** The Fleet is three independently usable components, not one binary. You can adopt Crafter, Warden, or Skipper only when you need them.
- **Not a paywall on the essentials.** The Fleet always relies on **Ikanos** and **Polychro**, which are fully open source (Apache 2.0).
- **Not an all-or-nothing platform.** Components compose, but none requires the others.

## :anchor: Dive deeper on the Shipyard

The complete, always-up-to-date Fleet documentation lives on the **Naftiko Shipyard**. Start here and keep exploring:

- :compass: [Concepts — Spec-Driven Integration](https://shipyard.naftiko.io/ikanos/latest/concepts/spec-driven-integration/)
- :ship: [Fleet Overview](https://shipyard.naftiko.io/fleet/latest/index.html)
- :hammer_and_wrench: [Crafter — the capability builder](https://shipyard.naftiko.io/fleet/latest/crafter/)
- :shield: [Warden — governance & policy](https://shipyard.naftiko.io/fleet/latest/warden/)
- :sailboat: [Skipper — fleet-wide orchestration](https://shipyard.naftiko.io/fleet/latest/skipper/)
- :ocean: [FAQ](https://shipyard.naftiko.io/fleet/latest/faq/)
- :mega: [Releases](https://shipyard.naftiko.io/fleet/latest/releases/)
- :telescope: [Roadmap](https://shipyard.naftiko.io/fleet/latest/roadmap/)

## :video_game: Try it in the Playground

Want to see the Fleet in action without installing anything? The **[Playground](https://shipyard.naftiko.io/playground)**. Jump straight into a guided tutorial:

- **[Track 1 — Context Engineering](https://shipyard.naftiko.io/playground/tutorial/1)** (mock → live → auth → shaping → legacy → writes → lookups)
- **[Track 2 — API Reusability](https://shipyard.naftiko.io/playground/tutorial/8)** (skill groups → aggregates → REST)
- **[Track 3 — API Orchestration](https://shipyard.naftiko.io/playground/tutorial/11)** (the Fleet Manifest capstone)

***

<img src="https://naftiko.github.io/docs/images/navi/navi_hello.svg" width="50">
