# BrewZilla — Monitor / Automatic / Manual control UX

**Status:** Accepted three-mode UX direction, implementation not started (2026-12-03).
**Backend contract:** [BrewAssistant three-mode and global ABORT contract](https://github.com/Jocke1970/brewassistant-beta/blob/dev/docs/brewzilla-mode-switch-abort-contract_sv.md).
**Architecture:** [ADR-001](ADR-001-frontend-backend-separation.md).

## One device, three operator modes

BrewZilla shall appear with consistent controls in Equipment View and Brewery View.

| Operator selection | What the UI displays and permits |
| --- | --- |
| **Monitor** | Device sensors and live process information, **no ordinary control requests** from the card or BA. An existing RAPT profile may continue independently. |
| **Automatic** | BrewAssistant supervises and executes **only implemented and source-authorized** control/process operations via its existing RCL path. It does *not* gain ownership of an active RAPT profile, timer, target or heater by changing the mode. **Requires BA installed and healthy.** |
| **Manual** | Monitoring plus operator-initiated control widgets for capabilities currently permitted by source ownership: target/heat/pump/utilization only where verified and allowed. BA automatic writes are disabled to prevent overwriting manual choices. |

**These are BrewZilla control modes**, distinct from BA's `Manual Brewing / Brewfather Brewing / RCL Brewing` source/timeline modes and distinct from `select.brewassistant_apply_mode` (confirmation/safety policy).

## Concept sketch — not working code

```text
 BREWZILLA Gen4.1                       Source: RAPT / RCL
 Current temp   [live value]            Target  [read-only value]
 Profile        [name/step]             Data    [fresh/stale]
 ┌──────────────────────────────────────────────────────────┐
 │ [  MONITOR  ] [  AUTOMATIC  ] [  MANUAL  ]                 │
 │ Effective role: ...  (requested role: ... / pending: ...) │
 │ Explanation: RAPT still owns active profile and target.  │
 ├──────────────────────────────────────────────────────────┤
 │ MANUAL ONLY: permitted target / pump / heater / utility  │
 │ controls when verified; locked operations show *why*.    │
 ├──────────────────────────────────────────────────────────┤
 │              ABORT · EMERGENCY STOP                     │
 │    Visible in every mode; no false physical OFF claim.   │
 └──────────────────────────────────────────────────────────┘
  [Status and diagnostics ▾]
```

Premium visual direction inspired by Łukasz's G40 control card: readable measurements, clean action groups, subtle health/owner indicators, expandable diagnostics. **ABORT stays prominent, outside tabs, conditional controls or expander panels.**

## Role switches during a brew — required flow

- `Monitor → Manual`: explicit operator selection, display capability-gated manual controls; never automatically act on BrewZilla.
- `Monitor/Manual → Automatic`: explicit selection and backend preflight/confirmation bound to the active session, step, freshness and source. **No new RAPT START**, no stale-plan replay.
- `Automatic → Manual`: BA must atomically revoke automatic writes and pending plans **before** manual controls become enabled. Do not send profile STOP or OFF/zero merely for switching.
- `Automatic/Manual → Monitor`: stop BA/UI's future ordinary commands and clear control grants; never infer profile stop or safe physical outputs.
- Source loss, profile identity change, restart or denied preflight: fail closed with **effective Monitor/Blocked**, not an optimistic Automatic/Manual toggle.
- Display `requested` and `effective` mode separately so rejected and pending transitions remain honest.

The card cannot enforce a control transition with JS state alone. BA (when installed) owns the authoritative state, session-bound permissions and action validation.

## Data authority and standalone use

- In a BA-managed RCL session: **Card → BA → RCL → BrewZilla**, never direct BZ writes; RAPT remains the active profile owner. Manual operator commands pass through BA's source and safety guard and then RCL.
- Without BA: Equipment View and Brewery View remain functional for readings. Automatic is unavailable. Manual controls may be provided **only if** an existing owning provider integration supplies a separately verified/approved control interface and the user explicitly opts in; never pretend BA guards or ABORT apply.
- No inferred pump flow, actual heater power or physical response from the mere existence of a switch entity; clearly separate readbacks, estimates and missing data.

## Global ABORT

- ABORT is a separately prioritized control in **all three modes**, as well as when mode selection is blocked, pending, failed or the session is absent.
- With BA available, use `button.brewassistant_abort_brewday` via `button.press`; no duplicate browser emergency algorithm or competing transport.
- Prioritize ABORT over in-flight automatic and manual commands. BA must lock out later writes as the first emergency step.
- UI gives outcome categories (`request initiated`, `commands failed or dispatched`, `HA readbacks`, `physical state unverified`). A cloud acknowledgement is never a guarantee of physical stop.
- If remote ABORT is unavailable due to HA/BA/RCL loss, **show that limitation explicitly and direct the operator to act on the physical machine**. An unavailable remote button is not a physical emergency stop.
- Rearm is separate, after physical verification, returns to Monitor, never starts/restarts brewing or automatically enables Manual/Automatic.

## Acceptance criteria

1. All three labels available as deliberate selections, with actual backend status rather than client-only state.
2. Mid-brew transitions in both directions, including race tests with pending auto/manual commands.
3. Manual actions cannot be silently overwritten by Automatic ticks.
4. Active RAPT profile never loses its owner simply because control mode changes.
5. Control gates reject stale/unknown session, RCL loss, abort latch and missing readbacks.
6. ABORT remains accessible under every UI condition and is never falsely reported as physical stop.
7. No BA installed: both views render, Automatic explicitly unavailable, no false BA controls.
8. HA restarts never silently restore command grants; stale states handled safely.
9. Backend tests, HA smoke and supervised water tests precede beta and migration of legacy UI.

## Implementation dependency

Existing BA code has read-only switching and ABORT, but its `brewzilla_observe_only.async_rearm()` requires a verified START transition; it does not yet support mid-brew `Monitor ↔ Automatic` activation or a separately guarded manual control mode. **Backend contract, state and transitions must be implemented and tested before enabling these UI controls.**
