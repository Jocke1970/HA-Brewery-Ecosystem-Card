# ADR-001 — Independent Brewery frontend, optional BrewAssistant process backend

**Status:** Accepted as an architectural direction (2026-12-03). **Implementation:** Not started.
**Scope:** HA-Brewery-Ecosystem-Card, with a matching decision documented in BrewAssistant.
**Development branch:** `dev` only. This ADR does not authorize a beta or stable release.

## Decision

**HA-Brewery-Ecosystem-Card is a standalone Home Assistant Lovelace frontend.**
It must operate **without BrewAssistant installed**. BrewAssistant, when present, is a **separate
optional process backend** that exposes its normalized state, guidance and guarded operations
through Home Assistant's standard entity and action interfaces.

The dependency is one-way: the card may discover and consume BrewAssistant; **BrewAssistant
must not import, depend on, install, or assume the card**.

The long-term goal is to **replace BrewAssistant's separate Lovelace UI**, not to remove BA's
Python backend. Existing BrewAssistant YAML cards are retained until corresponding behavior
is implemented, validated and explicitly migrated.

## Product scope: two views sharing one model

- **Equipment View:** Inventory, device identity, capabilities, measured values, availability,
  diagnostics and navigation to device-specific details. Supports Grainfather, BrewZilla/RAPT
  and other HA-integrated or manually represented equipment. No required BA dependency.
- **Brewery View:** User-configured physical relationships and flow/layout, e.g.
  brewing system → counterflow chiller → fermenter ↔ glycol chiller. Supports topology-only
  operation without BA. If BA is available, the same view **may overlay** live process stages,
  recommendations, outstanding operator decisions, source ownership and execution status.
- A configured relation is **not evidence** that a pump or fluid is actually flowing. Show
  measured, inferred and configured states distinctly.

The visual direction is a light, premium, readable interface inspired by the successful
Grainfather G40 card: prominent values, subtle status indicators, expandable diagnostics,
clear responsive layouts, and optional device-specific details. The UI is not a clone or
a direct import of Grainfather's frontend code.

## Architecture boundaries

```text
HA-Brewery-Ecosystem-Card (optional UI; no process decisions)
  ├─ reads HA entities from Grainfather, RAPT/RCL, sensors, manual HA devices
  └─ optionally reads BrewAssistant's normalized process state and allowed actions
                              │
                              ▼
BrewAssistant (optional; standalone process orchestration backend)
  ├─ recipe and session state / runtime progression / advice
  ├─ source selection and freshness / audit / safety / confirmation
  └─ verified calls to existing device integrations only
                              │
              Grainfather / RCL / other HA backends
                              │
                      Physical equipment
```

With RCL Brewing, the **only BA control path to BrewZilla** stays
`BrewAssistant → RAPT Cloud Link → BrewZilla`. RAPT/RCL owns its active profile.
A loss of RCL does **not** imply STOP or an automatic heater/pump OFF or zero utilization.
GF30 control remains within Grainfather's own guarded services and BA's explicit operating
rules when BA orchestrates it.

## Responsibility split

| Concern | Card | BrewAssistant | Device integrations |
| --- | --- | --- | --- |
| Discover and display HA devices | Yes | Not required | Publish devices/entities |
| User-configured equipment topology | Yes | No assumption about card state | N/A |
| Render temperature, status and freshness | Yes (never invent missing values) | May normalize process values | Provide raw values and source metadata |
| Recipe/process planning, step transitions, orchestration | No | Yes | Own hardware-native process where applicable |
| Safety guards, eligibility and command validation | Never trusted to enforce them | Yes for BA operations | Yes for each device's own services |
| Present confirmation, show feedback and result | Yes | Own confirmation/eligibility logic | Return observed results where supported |
| Execute device commands on behalf of BA | **Never directly** | Via approved device integration boundary | Own transport, control and readback |
| Historical process audit / recorder | Display | Own | Own raw telemetry where available |

If BA is absent, any device-specific controls displayed by the card must be explicitly opted in
and must use the **owning integration's existing permitted action**, not a new bypass route.
The card must not imply BA-level supervision when BA is not installed. Default read-only.

## Proposed frontend/backend interface — design contract, NOT yet implemented

Define a capability-oriented adapter layer, not a hardcoded list of entity IDs or device models.

**Equipment descriptor (normalized in the card adapter):**
`id`, `type`, `manufacturer`, `model`, `display_name`,
`source_integration`, `source_device_id`, `capabilities[]`,
`availability`, `measurements[]`, `quality/freshness`.
A manually linked piece of hardware can exist without any sensor or active command.

**Optional BA process descriptor (read via HA):**
session identifier; execution mode and source owner; current phase/step;
planned and observed setpoints; last valid observations; source/freshness status;
allowed operator actions with *reason when blocked*; pending confirmation/ack;
operation outcome and readback; alert severity; audit trail reference.

These are a **conceptual schema**, not promises that such entities/services currently exist.
Before coding the UI, inventory BA's existing entities and actions and agree a stable,
versioned read-only normalization and actions contract. UI states must handle `unknown`,
`unavailable`, stale, offline and partial features.

**Action pattern:** frontend presents intent → user explicitly confirms where required →
card invokes a BA-owned HA action with current identity/expected state → BA revalidates
all preconditions and uses the existing device integration → UI renders reported/readback
outcome. **No JavaScript-only safety decisions** and no direct RCL commands.

## Migration plan / gates

1. **Inventory:** map existing BrewAssistant YAML cards and each piece of operator behavior
   to current BA entities/actions; identify gaps. Do not copy backend decisions into JS.
2. **Equipment View v1:** read-only, standalone, config/visual editor, discovery + manual
   device binding, availability and honest freshness indicators. Test without BA installed.
3. **Brewery View v1:** manual physical links and read-only topology; no inferred live flow.
4. **BA integration adapter:** optional feature detection and normalized process readout.
   BA not present/disabled should not trigger error UI or break Equipment/Brewery views.
5. **Operator panels:** selectively migrate process controls, supervised confirmation, reject,
   ABORT and diagnostics one workflow at a time; invoke only BA-guarded actions.
6. **Parallel field verification:** retain legacy YAML cards during transition; cross-check
   rendering, states, safety gates and operator actions against live BA outputs.
7. **Retirement:** deprecate and eventually remove legacy BA dashboard examples only after
   parity, HA/hardware smoke testing, explicit user sign-off and versioned release notes.

### Required acceptance criteria before any legacy UI is retired

- The card works standalone without BA, with empty/mixed ecosystem configurations.
- BA works fully without the card and has no import/deployment/config dependency on it.
- Both views share the equipment model and correctly handle device associations.
- BA steps, ownership, stale/unavailable states, warnings, audit and operator responses
  are faithfully represented, without inventing timestamps, physical readbacks or flow.
- Supervised Apply and ABORT cannot bypass BA guards; loss of RCL never triggers accidental
  STOP/OFF/0. Test failure and reconnect paths.
- Tests and manual HA field checks pass on the **exact promoted SHA**, following
  `dev → beta → main`; stable release is not automatic.

## Non-goals (initial releases)

- Re-implement Grainfather/RAPT/BrewZilla protocols inside the card.
- Move the BA process engine or safety checks into JavaScript.
- Require BrewAssistant for the equipment overview.
- Enable unrestricted remote control for every discovered device.
- Rewrite or delete existing BrewAssistant YAML cards immediately.
