# BrewZilla — Equipment/Brewery UX contract (concept)

**Status:** Accepted UI requirements, **no implementation yet** (2026-12-03).
**Backend contract/source:** [BrewAssistant BrewZilla mode and ABORT requirements](https://github.com/Jocke1970/brewassistant-beta/blob/dev/docs/brewzilla-mode-switch-abort-contract_sv.md).
**Architecture:** [ADR-001](ADR-001-frontend-backend-separation.md).

## One BrewZilla device, two optional roles

The same BrewZilla equipment appears in Equipment View and Brewery View.

- **Observe / Övervaka:** read-only measurements and current source state. BrewAssistant does not send ordinary physical control writes. An active RAPT profile **may continue running independently**.
- **BA Assist / BA-styrning:** a deliberate operator choice to let BrewAssistant send **only** the controls its currently verified source owns. For RCL Brewing, this means its authorized heat-utilization/pump assistance through **BrewAssistant → RCL → BrewZilla**, *not* taking over RAPT profile, timer, target or normal heater regulation.
- The operator must be able to request role changes **during an active brew session**; turning on BA Assist requires **backend-owned preflight, explicit confirmation, source/session/step/freshness checks**. Merely toggling JavaScript state must never grant writes. Returning to Observe must disable **future BA output writes** without issuing an implicit STOP or heater/pump OFF/0.

Display effective BA role, owner, current session, source health, action eligibility and blocked reason separately. Show **request pending** and **request denied** states without changing the displayed effective mode optimistically.

## Emergency ABORT (top-priority action, outside role selector)

- ABORT remains prominently and directly accessible from both views while BrewZilla is being operated, independent of observe/control role, recipe step, pending confirmations, source mode, and any collapsed/hidden diagnostics.
- The action uses BA's `button.brewassistant_abort_brewday` when BA is actually available; **no additional direct device bypass and no duplicated JavaScript emergency algorithm**.
- Do not require switching modes, starting a session, passing BA control preflight or opening several modals to initiate ABORT.
- Show result categories distinctly: `requested`, `service failed`, `HA readback observed`, `physical state unverified`, and active ABORT lockout; don't claim safe hardware based only on HA/cloud ACK.
- REARM is **separate** and requires physical inspection/read-only; never restart brewing or grant BA Assist as a side effect.
- If BA/HA/RCL is unavailable, the UI must not fake functional remote ABORT. Expose a high-visibility warning that immediate **physical action on the equipment** may be required.
- The card is explicitly independent of BA: without BA installed, show plain device monitoring; BA-specific mode and ABORT action are unavailable and must not be misrepresented. Future device-native stop affordances require separate review of the owning integration's safety contract.

## Sketch (no actual implementation)

```text
BREWZILLA GEN4
  Brewery source  RAPT / RCL           Data  CONNECTED / STALE
  Active RAPT profile & current step   [read-only display]

  BrewAssistant role
  [ ÖVERVAKA ]  [ BEGÄR BA-STYRNING ]
  Source owner remains RAPT. Role switching does not STOP the profile.

  Current BA role: MONITORING / ASSIST ENABLED / PENDING / BLOCKED
  Reason: ...
  ---------------------------------------------------------------
  [             ABORT / EMERGENCY STOP                        ]
  Always visible. No misleading success message; check hardware.
  ---------------------------------------------------------------
  [Expand diagnostics] [Expand device-specific controls]
```

Visual inspiration: clear, premium responsive hierarchy and strong measured-value cards, compatible with the project's Grainfather G40-style direction. **Red/emergency action stands out without dominating everyday measurement display**.

## UI acceptance tests (prior to release)

- BA absent and BA offline: Equipment/Brewery still render correctly; no fake working BA controls.
- Active RAPT brew: Observe ↔ BA Assist request works on same session with no profile takeover.
- BA Assist request denied on stale telemetry, missing identity, ABORT latch or bad backend preflight.
- Observe selection immediately blocks BA outputs without stopping RAPT.
- ABORT accessible in both views, all modes and error conditions; backend failure visually distinct from physical stop.
- Reload and navigation preserve *actual backend status*, not stale frontend toggles.
- ABORT/rearm and concurrent command guards verified in BA tests first, then HA field tests. No release without those gates.

**Implementation dependency:** the BA backend currently lacks a general *mid-session role re-enable* transaction independent of verified START; document it and implement/test it in BA **before** wiring a BA Assist switch in this card.
