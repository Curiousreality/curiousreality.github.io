# CR-S400 — Research dossier

**Question:** Does a Touchscreen Have a Sensor Under Every Pixel?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Grid intersections vs display pixels, continuous centroid interpolation.

## Evidence notes
- But projected-capacitive panels usually use an electrode grid.
- The sensor has crossing lines, not one switch per pixel.
- The controller samples electrical changes at grid intersections.
- Several neighbouring readings form a contact pattern.
- An algorithm estimates the centre of that pattern.
- That estimate can fall between physical electrode crossings.
- The display pixel grid is a separate system.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Todd O’Connor, Microchip Technology, TB3064 / DS93064A, mTouch Projected Capacitive Touch Screen Sensing Theory of Operation. Describes orthogonal insulated electrode layers, commonly transparent conductive ITO, Tx/Rx intersections, mutual-capacitance measurement and coordinate mapping for multi-touch. https://ww1.microchip.com/downloads/en/DeviceDoc/93064A.pdf
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
