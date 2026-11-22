# Simulation Methods

The original course folders were reorganized by subject. Exercise filenames
such as `EX_3_1` and `Ex_10_3` retain their original course numbering.

## Exercises

| Topic | Original material |
| --- | --- |
| `exercises/basic-circuits` | `01_4U` |
| `exercises/diodes-and-rectifiers` | `02_4U` |
| `exercises/transformers` | `03_4U` |
| `exercises/power-supplies` | `04_4U` |
| `exercises/gate-drivers` | `05_4U` |
| `exercises/operational-amplifiers` | `06-07_4U`, `chapter_10`, `chapter_11` |
| `exercises/dc-motor-control` | `08_4U` |
| `exercises/mosfets` | `chapter_13` |

Custom `.inc`, `.cir`, `.lib`, `.asy`, and model files remain next to the
circuits that reference them, so relative LTspice paths continue to work.

## Other material

- `examples/transformer-precharge`: additional transformer simulation
- `projects/final-project`: final project and its result images
- `references/mosfets`: MOSFET documentation
- `references/dc-motor`: motor datasheet reference

LTspice-generated result files such as `.raw`, `.log`, `.fft`, and `.mout`
are intentionally excluded from Git. `.plt` plot settings are kept because
they can be useful when reopening a simulation.
