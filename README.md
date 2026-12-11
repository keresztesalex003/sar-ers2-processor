<img width="988" height="740" alt="image" src="https://github.com/user-attachments/assets/55cc1531-a4d3-499f-82b3-e1ae9dc32213" />


# ERS-2 SAR Range-Doppler Processor

MATLAB Live Script (`Processing_chain.mlx`) for processing ERS-2 Level 0 SAR raw data into focused SLC and multilook intensity images.

## Setup & Usage
- Place the `.raw` and `.ldr` files in the working folder and set `sceneID` in the `Configuration` section.
- Run the script **section by section** (*Run Section*) in order, using the save/load checkpoints between steps.

## Requirements
- Base MATLAB (no external toolbox is required for the implemented pipeline.

## Performance & Memory
- Block sizes are kept small (e.g. `blockAz = 16` in RCMC) due to processing large complex matrices (~5616×28600) on an 8 GB RAM system; users with more memory can increase block sizes (especially in RCMC) for faster execution.
