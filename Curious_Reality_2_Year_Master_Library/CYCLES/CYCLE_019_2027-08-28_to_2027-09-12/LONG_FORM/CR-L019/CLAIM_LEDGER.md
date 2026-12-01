# CR-L019 — Claim ledger

| Claim | Classification | Boundary / source |
|---|---|---|
| A mutual-capacitance sensor uses transmitter and receiver electrodes whose intersections form sensing nodes. | FACT | Microchip TB3064 describes orthogonal insulated electrode layers and node intersections; layouts vary. |
| A finger near a mutual-capacitance node disrupts the electric field and reduces measured coupling between Tx and Rx. | FACT | TI CapTIvate guide and Microchip TB3064; describe as a common projected-capacitive implementation. |
| Controllers estimate touch coordinates from a pattern of measurements across the matrix. | FACT | Microchip documents node measurements and X/Y coordinate pairing; algorithms vary by controller. |
| Mutual-capacitance designs can support multiple simultaneous touches. | FACT | TI and Microchip describe multi-touch; real limits depend on sensor and controller design. |
| Self-capacitance measures an electrode relative to ground and usually changes in the opposite direction to mutual-cap touch sensing. | FACT | TI guide: finger typically increases self-capacitance; distinguish architectures. |
| Water, gloves and electromagnetic noise can affect touch sensing. | FACT | NXP test results are specific to one LPC800 demo; do not generalize pass/fail outcomes. |
| A standard capacitive panel does not inherently measure applied force. | FACT | Position sensing is capacitive; force sensing requires a distinct/additional technology. |
| The detected point is an estimate rather than a physical sensor at every display pixel. | INTERPRETATION | Inferred from electrode matrix and coordinate calculation; no pixel-level sensor claim. |
