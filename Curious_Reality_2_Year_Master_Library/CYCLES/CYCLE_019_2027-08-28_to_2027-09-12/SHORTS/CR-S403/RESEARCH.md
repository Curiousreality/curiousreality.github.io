# CR-S403 — Research dossier

**Question:** Why Can a Stylus Work When a Pencil Cannot?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Wood pencil vs conductive passive stylus vs active stylus cross-section.

## Evidence notes
- A passive capacitive stylus uses a conductive tip.
- The tip couples to the screen’s electric field much like a finger.
- Its size is limited by the signal the controller can detect.
- An active stylus can use a separate electronic signalling method.
- That can support a much finer tip and extra features.
- Not every screen supports every active pen protocol.
- The controller must be designed to recognize that signal.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
- Todd O’Connor, Microchip Technology, TB3064 / DS93064A, mTouch Projected Capacitive Touch Screen Sensing Theory of Operation. Describes orthogonal insulated electrode layers, commonly transparent conductive ITO, Tx/Rx intersections, mutual-capacitance measurement and coordinate mapping for multi-touch. https://ww1.microchip.com/downloads/en/DeviceDoc/93064A.pdf
