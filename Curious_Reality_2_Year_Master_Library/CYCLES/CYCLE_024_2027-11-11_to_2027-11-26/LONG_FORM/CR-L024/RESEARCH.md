# CR-L024 — Research dossier

**Central question:** How Can Headphones Cancel Noise Without Blocking It?
**Editorial framing:** Active noise control in headphones: microphone sensing, signal processing, secondary acoustic source, destructive interference, feedback/feedforward architectures and practical limits.
**Research boundary:** Use the standard vapor-compression/active-noise-control model as a baseline, and identify model-to-model or system-to-system variation where relevant. No unsupported performance values are used.

## Established findings
- Active noise control produces a secondary acoustic wave intended to reduce the unwanted sound pressure at a target location.
- For equal-frequency waves of similar amplitude, a phase difference near 180 degrees can produce destructive interference at a point.
- Feedforward systems use a reference microphone to detect noise before it reaches the listener.
- Feedback systems use a microphone near the ear to measure residual sound; hybrid systems combine approaches.
- Controller delay and acoustic-path mismatch constrain the frequency range and stability of ANC systems.
- ANC headphones often perform especially well against steady low-frequency noise, while passive materials also contribute.
- A cushion leak or microphone-to-ear frequency-response mismatch can reduce performance or create local noise enhancement.
- Noise cancellation is local and conditional; it does not create silence throughout the surrounding room.

## Uncertainty and limits
- Real appliances/headphones vary in geometry, controls, component selection and operating conditions. Do not imply every product uses an identical circuit or algorithm.
- The diagrams and microscopic cutaways are explanatory visualizations unless a real measurement or directly recorded view is identified.
- No numerical efficiency, temperature, attenuation or performance value should be shown unless it is linked to a named source and its test conditions.

## Source register
- **IEEE Technology Navigator, Active Noise Reduction.** Explains destructive interference, feedforward/feedback/hybrid architectures, microphones, signal processing and why low-frequency reduction is a common strength. URL: https://technav.ieee.org/topic/active-noise-reduction/
- **An, Wu & Liu (2022), Feedback Controller Optimization for Active Noise Control Headphones Considering Frequency Response Mismatch between Microphone and Human Ear, Applied Sciences 12(3), 977.** Peer-reviewed study showing microphone-to-ear frequency-response mismatch can reduce cancellation performance; reports low-frequency performance trade-offs and possible high-frequency enhancement. URL: https://www.mdpi.com/2076-3417/12/3/977
- **Selective fixed-filter active noise control based on frequency response matching in headphones (Applied Acoustics, 2023).** Discusses feedforward/feedback ANC, path delay, amplitude/phase accuracy and adaptive filter limits. URL: https://www.sciencedirect.com/science/article/pii/S0003682X23003031
- **Guldenschuh & Höldrich (2013), Prediction filter design for active noise cancellation headphones, IET Signal Processing.** Explains prediction requirements arising from latency in digital active noise control headphones. URL: https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-spr.2012.0161

## Claim handling
- **FACT:** The established mechanism as described in the listed engineering references.
- **CONTEXT:** Product architecture and performance vary by design and operating condition.
- **INTERPRETATION:** The narrative connects the mechanism to an intuitive, observable result.
- Do not present a simulated flow, waveform or internal cutaway as a real camera recording.
