# CR-L031 — Research dossier: MRI without X-rays

**Central question:** How Can MRI Make Images Without Using X-Rays?

## Editorial promise
Explain the full signal chain: hydrogen proton magnetization → main magnetic field → RF excitation → relaxation and receiver signal → gradient-based spatial encoding → k-space sampling → image reconstruction. Viewers should understand why “MRI sees through the body” is an incomplete metaphor.

## FACT — established
- MRI uses a strong static magnetic field and radiofrequency energy; the signal comes mainly from protons in body fat and water.
- The main field creates a net longitudinal magnetization; an RF pulse excites/tips that magnetization.
- After excitation, signal is received by coils as the magnetization evolves and relaxes.
- Gradient fields encode spatial position through frequency and phase changes; slice-selection, frequency-encoding and phase-encoding are distinct operations.
- Acquired data are arranged in k-space and reconstructed into image-space values, conventionally using Fourier methods.
- T1 and T2 describe different relaxation processes; image contrast depends on tissue properties and pulse-sequence timing.
- MRI does not use ionizing X-rays, but strong static, gradient and RF fields create specific safety requirements.

## UNCERTAINTY / CONTEXT
- Exact signal intensity and image appearance depend on field strength, coil, pulse sequence, timing, reconstruction, motion and tissue characteristics.
- No one sequence makes every tissue property visible; image interpretation is contextual.
- Functional MRI commonly measures BOLD-related hemodynamic changes indirectly related to neural activity; it does not record individual neuronal firing directly.
- Diffusion-weighted signal is sensitive to water motion, but it is not a literal movie of individual molecules.

## INTERPRETATION
- The scanner does not take a hidden photograph. It engineers a controlled magnetic response, receives weak radio signals, encodes position and reconstructs an image.
- The strongest narrative reveal is that the image is mathematically reconstructed from position-encoded signals rather than reflected light or transmitted X-rays.

## What must NOT be claimed
- Do not say MRI uses no energy or has no safety risks.
- Do not equate T1/T2 with simple healthy/diseased labels.
- Do not imply functional MRI reads thoughts or directly detects neural electrical spikes.
- Do not present k-space as a literal anatomical map.
- Do not claim every MRI requires gadolinium contrast.
- Do not present a conceptual proton animation as a literal photograph of quantum spins.

## Claim map
- Main field / proton source / RF / receive signal: FDA, NIST, NIBIB.
- Gradients and spatial encoding: NIST, Stanford Medicine, University of Michigan educational notes.
- Safety / non-ionizing distinction: FDA, RadiologyInfo.
- Sequence contrast and advanced methods: Stanford Medicine MRI education resource.

## Sources
- FDA — MRI (Magnetic Resonance Imaging). https://www.fda.gov/radiation-emitting-products/medical-imaging/mri-magnetic-resonance-imaging
  - Supports: MRI uses strong magnetic fields and radiofrequency energy; much of the signal arises from protons in water and fat. FDA describes receiver coils, signal acquisition and optional gadolinium-based contrast.
- NIST — How Does an MRI Machine Work?. https://www.nist.gov/how-do-you-measure-it/how-does-mri-machine-work
  - Supports: Explains proton alignment, RF excitation, relaxation signals, gradient fields for spatial encoding and computer reconstruction.
- NIBIB — Magnetic Resonance Imaging Fact Sheet. https://www.nibib.nih.gov/sites/default/files/2022-05/Fact-Sheet-Magnetic-Resonance-Imaging-MRI.pdf
  - Supports: Explains MRI as a non-invasive imaging method based on excitation and detection of proton signals, without ionizing radiation.
- RadiologyInfo — MRI Safety. https://www.radiologyinfo.org/en/info/mr
  - Supports: Describes the magnetic field, radiofrequency energy, gradients, slice reconstruction and screening considerations for MRI environments.
- Stanford Medicine — MRI Principles Videos. https://med.stanford.edu/bmrgroup/education/mri-physics.html
  - Supports: Educational sequence covering excitation, spatial encoding, image formation, contrast, k-space, T1/T2, diffusion and pulse sequences.
- University of Michigan — MRI spatial encoding and k-space notes. https://socr.umich.edu/BPAD1/BPAD1_notes/BPAD1_Chap04_MRI.html
  - Supports: Detailed educational notes on slice selection, frequency encoding and phase encoding gradients.
- FDA — MRI Benefits and Risks. https://www.fda.gov/radiation-emitting-products/mri-magnetic-resonance-imaging/benefits-and-risks
  - Supports: MRI avoids ionizing radiation but has strong static, gradient and radiofrequency fields with specific safety considerations.