# CR-S858 — Research dossier

**Title:** How Does a Page Turn Become Visible on E Ink?
**Central question:** How Does a Page Turn Become Visible on E Ink?

## FACT — established
- A common monochrome electrophoretic ink system uses charged black and white pigment particles suspended in fluid inside microcapsules or microcups.
- An applied electric field moves selected particles toward the visible surface, changing the local reflectance and therefore the visible pixel state.
- E Ink describes its displays as bistable: no power is needed to maintain an unchanged image after it has been updated.
- Power is still required to update the display, and other device subsystems such as processors, wireless radios and front lights remain separate loads.
- Driving waveforms influence response time, ghosting, flicker, power use, DC balance and reliability.

## UNCERTAINTY / CONTEXT
- Particle architecture, capsule versus microcup structures, colour layers, backplanes and waveforms differ across product families.
- Refresh time and image quality depend on panel generation, waveform, temperature, update mode and the previous pixel state.
- A zero image-hold-power statement is not a claim that an entire e-reader or sign consumes zero electricity.

## What must NOT be claimed
- Do not call electrophoretic e-paper an LCD or OLED.
- Do not say the whole device is power-free while the image is visible.
- Do not imply every colour E Ink product uses the same pigment architecture.
- Do not claim all panels share the same refresh speed or temperature range.

## Core narrative boundary
How Does a Page Turn Become Visible on E Ink? examined through the journey from text data to an addressed pixel pattern; the explanation identifies the mechanism, supporting evidence and its limits.

## Sources
- **E Ink Technology — FAQ: How Electronic Paper Works** — https://www.eink.com/tech/detail/FAQ
  - Supports: E Ink says electrophoretic displays are bistable: they consume power while the image is updated, but no power is needed to maintain a displayed image. Update energy and time depend on panel size and mode.
- **E Ink Technology — Electronic Ink: How It Works** — https://www.eink.com/tech/detail/How_it_works
  - Supports: The two-particle monochrome system uses millions of microcapsules containing positively charged black and negatively charged white particles in clear fluid; an electric field moves selected particles toward the visible surface.
- **Feng, Xiong & Liu (2026) — Research Progress and Challenges in Driving Waveform Design for Electrophoretic E-Paper** — https://doi.org/10.3724/CJLCD.2026-0098
  - Supports: The 2026 review describes low-power bistable reflective imaging and explains that driving waveforms affect response time, ghosting, flicker, power consumption, DC balance and reliability.
- **E Ink Technology — Electronic Paper Display Technology** — https://www.eink.com/tech
  - Supports: E Ink displays are reflective and use electrophoretic particle movement; different product families and colour systems use different particle and optical-stack designs.

## Short-specific research focus
- Mechanism: software lays out the page, maps it to pixel targets and the display controller applies waveforms to the selected electrodes
- Supporting evidence: E Ink matrix displays use a TFT array to address pixels and waveforms to move pigment particles
- Claim boundary: text rendering and the electrophoretic optical layer are separate stages in the device
- Story payoff: software chooses the page while the particles create its visible pattern
