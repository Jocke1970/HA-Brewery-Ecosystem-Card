# BrewAssistant optional adapter — first mapping and implementation plan

**Status:** Design / inventory only. No card implementation, control change or release.
**Source inventory:** [BrewAssistant UI inventory v1 (`dev`)](https://github.com/Jocke1970/brewassistant-beta/blob/dev/docs/ui-migration-inventory-v1_sv.md)
**Architecture:** [ADR-001](ADR-001-frontend-backend-separation.md).

## Goal

The card runs **fully without BrewAssistant** as a standalone, brand-independent Equipment View and Brewery View. When BrewAssistant is present, its **optional adapter** enriches Brewery View with phase/step, process guidance, source ownership, safety/eligibility and guarded operator actions.

BrewAssistant remains an independent Python process backend. It must not depend on this card.

## Source inventory snapshot

BrewAssistant `dev`, tree SHA `b968b733fe139d192fd5d9542580732720c362b2`, contains **39 canonical English YAML UI cards and 39 Swedish mirrors** in `dashboard/cards/`, plus a draft JS temperature gauge and other dashboard files. `services.yaml` describes **34 HA services**. `__init__.py` additionally registers `cooling_confirm_override` and `cooling_clear_override`, currently missing from `services.yaml` metadata.

The UI exposes both guarded BA actions and some **legacy direct BrewZilla device toggles**. These must not be blindly ported to a generic device card.

## Proposed adapter boundaries

| Area | Data source | Design treatment |
| --- | --- | --- |
| Equipment discovery and sensors | Device integrations in HA, **not BA** | Adapter per provider with capabilities/availability, supporting manual devices |
| Equipment topology | User-selected physical connections | Configured links are not observed live flows |
| Brewing process | BA's existing normalized `sensor.brewassistant_brewday_runtime_*` | Optional Brewery overlay, source/step/progress only if fresh |
| Source and safety | BA source age, operator-control state, RCL/Grainfather diagnostics | Explicit owner, state, stale/unavailable reasons |
| Operator requests | BA button entities and `brewassistant.*` services | User intent, backend-confirmed eligibility, robust error/readback feedback |
| Manual Brewday | BA-owned runtime and manual Brewday services | Future optional operator panel, no JS-owned step progression |
| Fermentation | BA runtime/provider/GF30 supervised actions; Grainfather telemetry | Combine provider status with equipment measurements, never infer pump state |
| Cooling/CFC | BA cooling state and confirmation/override operations | Read-only first; operate only through correct BA action |
| Serving/Carbonation | Existing BA normalized entities/services | Optional future modules, not required for Equipment v1 |

## Migration priority

1. **Standalone equipment contract**: stable device descriptor, source adapter, capability-aware read-only rendering. Use Grainfather G40 UI as *visual inspiration* only.
2. **Standalone Brewery topology**: user-configured physical links and placement; no invented flow, heat, pump or compressor activity.
3. **BA read-only process overlay**: normalized runtime, source ownership, next step and unavailable/stale handling.
4. **BA actions contract**: explicit action descriptor, preflight/confirmation, expected-session or expected-step identity, backend validation, outcome/readback. Review availability of existing metadata before designing new entities.
5. **Migrate high-risk controls last**: Manual Brewday, BrewZilla orchestration/ABORT, GF30 supervised target, Mash-In/Sparge and cooling confirms. Keep old UI until measured parity and sign-off.

## Safety constraints

- When BA is orchestrating BrewZilla: **Card → BA → RCL → BrewZilla** only.
- RCL/RAPT remains the owner of the active BrewZilla profile. RCL failure must not trigger implicit STOP, heater/pump OFF, utilization 0 or step advance.
- UI confirmation is **not** a substitute for backend eligibility checks.
- Without BA, any optional device-native control must be distinct from BA Supervised Apply and obey that device integration's own contract. Default to read-only.
- Online/available, measured, inferred, cached, configured and unsupported states must remain visibly different.
- GF30 and GC2 may be represented as linked equipment; a configured link does **not** prove GC2 circulation.

## BrewZilla-specific operating contract

[Monitor / Automatic / Manual + global ABORT UX contract](BREWZILLA_CONTROL_UX.md). Operators must be able to switch modes mid-brew. Automatic means BA-guided control within its verified source permissions; Manual means explicitly initiated operator actions with no background BA writes. ABORT overrides both when BA is available. The BA backend still needs a verified mid-session activation and a separate guarded manual-command mode before the UI can enable these features.

## First implementation gate

Before code: review BA's four most safety-sensitive UI cards and their backend owners:
`brewday_control_status`, `brewday_operator_actions`, `brewassistant_manual_brewday` and `gf30_supervised_target`.
Document exact action eligibility, confirmation parameters, source ownership and readback behavior.

Then implement Equipment View without importing any BrewAssistant component. **Do not migrate the old UI en masse.**
