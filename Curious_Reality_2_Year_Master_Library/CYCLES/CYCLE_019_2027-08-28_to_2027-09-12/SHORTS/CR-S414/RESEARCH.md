# CR-S414 — Research dossier

**Question:** Why Does Touch Accuracy Change Near the Edge?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Touch near center vs edge, electrode pattern and field lines.

## Evidence notes
- The electrode pattern may end or change geometry there.
- The electric field has fewer neighbouring nodes to compare.
- The controller may use edge compensation algorithms.
- Cover glass shape and bezel design also matter.
- The contact area can extend beyond the active sensor region.
- Different devices solve the boundary problem differently.
- A reported edge coordinate is an estimate from available data.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
- Todd O’Connor, Microchip Technology, TB3064 / DS93064A, mTouch Projected Capacitive Touch Screen Sensing Theory of Operation. Describes orthogonal insulated electrode layers, commonly transparent conductive ITO, Tx/Rx intersections, mutual-capacitance measurement and coordinate mapping for multi-touch. https://ww1.microchip.com/downloads/en/DeviceDoc/93064A.pdf
