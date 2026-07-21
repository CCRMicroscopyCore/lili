<img width="200" height="79" alt="Confocal_core_icon_transparent_small" src="https://github.com/user-attachments/assets/ea2762f1-0805-43bf-aaf2-fe46731f376a" />

# Overview

Image analysis of cropped sections of CD31/Ki-67 and CD31/FOXO1 tumor images. Exported .LIF images to TIF, denoised in NIS-Elements.

<img width="1544" height="1001" alt="image" src="https://github.com/user-attachments/assets/84ff4146-2f3f-4c52-9282-a5f99b4578a3" />

# Image post-processing

## Denoise.AI

Denoised in NIS-Elements AR v. 6.10.02 using Denoise.ai.

# Image analysis

Written in Python v. 3.12.9

Use denoised images

## Segmentation

CD31 vessels and DAPI-stained nuclei were segmented using custom trained Cellpose3 deep-learning AI models. 
(Stringer, C., Pachitariu, M. Cellpose3: one-click image restoration for improved cellular segmentation. Nat Methods 22, 592–599 (2025). https://doi.org/10.1038/s41592-025-02595-5)

Models trained using computational resources from HPC Biowulf cluster (https://hpc.nih.gov)

Please use models: _lili_cd31_01_ and _lili_nuc_01_ respectively.
