# HA-Brewery-Ecosystem-Card

> [!CAUTION]
> ## 🚧 EARLY DEVELOPMENT — NOT READY FOR USE
>
> **This project is currently in the planning and early development stage.**
> There is **no usable Home Assistant card, no supported installation process, and no stable release** yet.
> Features and compatibility mentioned below are **design goals, not implemented or verified functionality**.
> **Do not install or rely on this repository for monitoring, automation, or control of brewing equipment.**

**A proposed modular, brand-independent Home Assistant card** for visualizing a homebrewing equipment ecosystem — from brewing systems to fermentation and cooling equipment.

> [!NOTE]
> **Accepted architecture direction:** This card is a standalone frontend; BrewAssistant is an optional, independent process backend. [Read ADR-001](docs/ADR-001-frontend-backend-separation.md) · [Optional BrewAssistant adapter plan](docs/BREWASSISTANT_ADAPTER_PLAN.md). Existing BrewAssistant UI is not being removed yet.

## Project vision: one ecosystem, two views

### Equipment View
An overview of discovered and manually configured brewing equipment, showing each device's identity, capabilities, data-source health and available measurements **when supported by future integrations**.

### Brewery View
A configurable layout of the brewery and its real-world relationships: for example, a brewing system connected to a counterflow chiller, a fermenter connected to a glycol chiller, and associated temperature sensors.

These relationships will be **user-configured**, not inferred from coincidental device names. A configured connection must not be presented as proof of actual fluid flow or equipment operation.

## Planned compatibility

The architecture is intended to be **brand-independent**, with possible adapters for:

- **Grainfather:** G30, G40, G70, GF30, GCA and related cooling equipment such as GC2/GC4, subject to available integrations and actual telemetry.
- **BrewZilla / RAPT:** supported controllers and sensors, through their existing Home Assistant integrations.
- **Other equipment:** manually configured accessories and Home Assistant entities, including chillers, pumps, heaters and temperature sensors.

**This list is aspirational, not a compatibility guarantee.** Each model, protocol, data source and feature must be evaluated separately. Equipment without telemetry may be shown as an explicitly manual or indirectly observed device.

## Design principles

- **Read-only by default.** Do not introduce a new or parallel hardware-control path through this card.
- **Reuse existing Home Assistant integrations.** The card should visualize their entities/capabilities rather than duplicate protocol clients.
- **Capability-based UI.** Never infer supported actions solely from brand or model.
- **Honest telemetry.** Distinguish live measurements, cached values, estimates, user-defined links and unknown/unavailable data.
- **Hardware safety.** Any future control must remain subject to the owning integration's permission, confirmation and readback rules.
- **Maintainable adapters.** Allow manufacturers and models to be added without hardcoding one brewery configuration.

## Development and releases

This repository uses the following branches:

| Branch | Purpose |
| --- | --- |
| `dev` | Experimental development and design |
| `beta` | Candidate builds after validation |
| `main` | Stable releases, once the project is ready |

**Current status: concept / initial repository setup.** No release milestone has been completed.

We welcome ideas and discussion, but please do not treat mockups or proposed device lists as available functionality.

---

*Early development project — scope, UI and architecture may change significantly.*
