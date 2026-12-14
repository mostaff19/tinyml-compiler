# tinyml-compiler

A model compiler for Arm Cortex-M microcontrollers, demonstrated with a gym rep coach.

**Status:** just started. Nothing below works yet.

## Plan
| By | Goal |
|---|---|
| Mid-January 2027 | Rep coach running on hand-written inference code |
| Easter 2027 | Compiler handles the rep coach model |
| May 2027 | Works on several different models |
| August 2027 | Faster, measured against TensorFlow Lite Micro with CMSIS-NN, published |

## Hardware
STM32 Nucleo-F446RE (Cortex-M4) and MPU-6050 motion sensor.

## Folders
- `firmware/` C code that runs on the board
- `model/` data collection and training (Python)
- `compiler/` the tool that turns a model into C
- `tests/` checks that outputs match the reference
- `docs/` weekly checklists and notes
