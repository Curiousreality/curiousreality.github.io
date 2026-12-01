# CR-S846 — Claim ledger

| Claim | Class | Evidence | Boundary / wording control |
|---|---|---|---|
| the controller updates selected pixels or regions instead of refreshing the entire panel | FACT / MECHANISM | Cycle source register; see RESEARCH.md | repeated partial updates can increase ghosting and may require a broader refresh |
| E Ink states that unchanged regions do not require updating in supported partial-update modes | FACT / OBSERVATION | Cycle source register; see RESEARCH.md | Interpret within the relevant panel or network specification. |
| a small visual change can require a small physical update | INTERPRETATION | Synthesis of cited sources | Do not extend beyond the evidence described. |

## Additional limits
- Do not call electrophoretic e-paper an LCD or OLED.
- Do not say the whole device is power-free while the image is visible.
- Do not imply every colour E Ink product uses the same pigment architecture.
- Do not claim all panels share the same refresh speed or temperature range.

## Short-specific limits
- repeated partial updates can increase ghosting and may require a broader refresh
- partial refresh means only the page file changes in memory
- every pixel must be rewritten on every update
