# VM-Medical

### Vision Mamba Architectures for Medical Image Analysis

![methods](https://img.shields.io/badge/methods-182-1f6feb) ![datasets](https://img.shields.io/badge/datasets-29-1f6feb) ![with code](https://img.shields.io/badge/with%20code-62%20of%20182-2da44e) ![window](https://img.shields.io/badge/window-Jan%202024%20to%208%20Dec%202026-8250df)

Companion repository for our survey of medical Vision Mamba. It catalogues **182 architectures** and **29 benchmark datasets**, found through a systematic search of five databases (IEEE Xplore, PubMed, Scopus, the ACM Digital Library and arXiv) from January 2024 to 8 December 2026.

The survey organizes the field by **how each model flattens a non-causal image into a 1D sequence**, not by clinical task. That ordering decision is what most separates one medical Vision Mamba from another, and Section 2 below is the short version of it.

Companion repositories: [Concept-Based-Explanation](https://github.com/razanharith/Concept-Based-Explanation) | [efficient-medseg](https://github.com/razanharith/efficient-medseg)

Last updated: 16 December 2026

---

## Contents

1. [Serialization taxonomy](#1-serialization-taxonomy)
2. [Corpus at a glance](#2-corpus-at-a-glance)
3. [Benchmark datasets](#3-benchmark-datasets)
4. [Surveyed methods](#4-surveyed-methods)
5. [Benchmark reporting](#5-benchmark-reporting)
6. [Citation](#6-citation)

---

## 1. Serialization taxonomy

Six families, compared on the four properties that matter clinically: whether voxels adjacent in the image stay adjacent in the sequence (**continuity**), whether the order respects anatomy rather than the pixel grid (**anatomical fidelity**), how far two voxels can be and still interact in one scan, and what the scheme costs in **passes**.

| Family | Representative methods | Passes | Spatial continuity | Anatomical fidelity | Principal limitation |
|---|---|---|---|---|---|
| **Unidirectional** | Mamba (raster baseline) | 1 | Broken along one axis | None | Causal in a non-causal domain; half the context unreachable |
| **Bidirectional** | Vim, ABE-Mamba | 2 | Broken along one axis | None | Fixes causality but not the flattening order |
| **Cross-directional** | VMamba, VM-UNet, VM-UNet-V2, TM-UNet, SliceMamba | 4 | Full within the plane | None | No notion of depth; four passes per block |
| **Volumetric, directional** | SegMamba | 3 | Planar plus inter-slice | Slice adjacency only | Depth treated as a correction to an in-plane order |
| **Volumetric, planar** | SegMamba-V2, MobileViM | 3 | All three anatomical planes | Clinical viewing axes | One pass per orientation on the full volume |
| **Space-filling** | ZigMa, SAM-GPT, SFMU, FermatSyn | 1 | Preserved by construction | None | Blind to content; locality is geometric, not anatomical |
| **Content-adaptive and structure-derived** | Switch-UMamba, TGMamba, MamMIL, N6-TreeMamba, Geo-Axial U-Mamba, Geo-Mamba | 1 to 2 | Derived from the data | Highest of the six | Order is learned or graph-derived, never from segmented anatomy |

Read across the six, the field has improved how faithfully a *fixed geometric* pattern is traversed. Only the last family derives the order from the data, and no method yet derives it from segmented anatomy. That gap is the survey's main open problem.

---

## 2. Corpus at a glance

| Year | Works | Release code | Rate |
|---|---|---|---|
| 2024 | 32 | 22 | 69% |
| 2025 | 48 | 18 | 38% |
| 2026 | 102 | 22 | 22% |
| **Total** | **182** | **62** | **34.1%** |

Code availability was checked by opening each advertised repository and confirming that it still serves code rather than a placeholder (December 2026). Four repositories resolve but hold no code, and one has since been withdrawn; they are marked **Announced** and **Withdrawn** below rather than counted as releases. A green **Yes** links to the repository.

| Theme | Works |
|---|---|
| Medical Image Segmentation | 128 |
| Diagnostic and Prognostic Analysis | 28 |
| Generative and Inverse Problems | 20 |
| Emerging and Other Applications | 6 |

---

## 3. Benchmark datasets

The 29 datasets the surveyed works evaluate on, grouped by the year each entered the corpus. Nineteen are used purely for segmentation, and four more support segmentation jointly with classification or registration, so 23 of the 29 carry a segmentation protocol.

| Cohort | Dataset | Task | Target |
|---|---|---|---|
| 2026 | MSD Pancreas | Segmentation | Pancreas |
| 2026 | CBCT Dental | Segmentation | Tooth / root |
| 2026 | CTPA | Segmentation | Pulmonary |
| 2026 | ImageCAS | Segmentation | Coronary |
| 2026 | Lumbar Spine | Segmentation | Spine |
| 2026 | BCS Liver | Segmentation | Liver |
| 2026 | DRIVE / STARE | Segmentation | Retinal |
| 2026 | TCGA-BRCA | Prediction | Breast |
| 2026 | IU X-Ray | Report generation / classification | Heart, lung |
| 2026 | ISIC / PH2 skin lesions | Segmentation / classification | Skin |
| 2026 | Lung Tumor | Segmentation | Lung |
| 2025 | Synapse | Segmentation | Abdomen |
| 2025 | AMOS / TotalSegmentator | Segmentation | Multi-organ |
| 2025 | FLARE22 / 23 | Segmentation | Abdomen |
| 2025 | BTCV | Segmentation | Abdomen |
| 2025 | WORD | Segmentation | Abdomen |
| 2025 | BraTS 2021 / 2023 | Segmentation / registration | Brain tumor |
| 2025 | LIDC-IDRI | Segmentation / classification | Lung nodule |
| 2025 | ACDC | Segmentation | Heart |
| 2025 | MedMNIST | Classification | Multi-organ |
| 2025 | BUSI / Dataset B | Segmentation / classification | Breast |
| 2025 | Kvasir / CVC-ClinicDB | Segmentation | Polyp |
| Prior | ADNI | Classification | Brain |
| Prior | fastMRI | Restoration | Knee, brain |
| Prior | MSD Liver | Segmentation | Liver |
| Prior | Spine-Generic | Segmentation | Spinal cord |
| Prior | LiTS | Segmentation | Liver |
| Prior | GlaS | Segmentation | Gland |
| Prior | NIH ChestX-ray | Classification | Lungs |

---

## 4. Surveyed methods

All 182 works, grouped by theme and sorted newest first. The machine-readable version is in [`data/methods.csv`](data/methods.csv).

### Medical Image Segmentation

*128 methods*

| Year | Method | Venue | Category | Code |
|---|---|---|---|---|
| 2026 | ABE-Mamba | ESWA (Elsevier) | Few-shot Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | ACM-UNet | BSPC (Elsevier) | Segmentation - Hybrid | ![Announced](https://img.shields.io/badge/Announced-orange?style=flat-square) |
| 2026 | ADAU-MambaBot | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | AFGP-Mamba | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | AML-Net | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | BAM-UNet | ESWA (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | CCD-Mamba | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | CFMFormer | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | CMS-UNet | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | DB-MSMUNet | arXiv | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | DGSA-Net | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | DMS-Mamba | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | DSNet-Mamba | MICCAI/LNCS (Springer) | Segmentation | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/11progress/DSNet-Mamba) |
| 2026 | Dual-Decoder Mamba GAN | Neurocomputing | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | EF-Mamba | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | FMaMIL | Pattern Recognition | Weakly-supervised Seg. | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/chenghangbei0702/FMaMIL) |
| 2026 | FreqMamba | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Frequency-Aware Mamba | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | FWMamba-UNet | MICCAI/LNCS (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/unumbrela/FWMamba-UNet) |
| 2026 | Geo-Axial U-Mamba | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | GPSAFormer | BSPC (Elsevier) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/shandian9876/TransUNETR) |
| 2026 | HG-Mamba | Information Fusion (Elsevier) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | HH-VSS Few-Shot | IEEE TCSS | Few-shot Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | HRAM-Mamba | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Hybrid T-Mamba WSL | MICCAI/LNCS (Springer) | Weakly-supervised Seg. | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | LiteBUS-SSM | SPIE | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | M3amba | BSPC (Elsevier) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Mamba VesselNet++ | ACM TOMM | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/CC0117/MambaVesselNet) |
| 2026 | MASM-Net | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MCF-Net | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MCF-UNet | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MCM-UNet | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MedMamba | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MFANet | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MFD Mamba-Transformer | IEEE TAI | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MFS-MUnet | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MFTMamba-UNet | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MNSG-Net | BSPC (Elsevier) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ViolentLittleHead/MNSG-Net) |
| 2026 | MS-UMamba | CCIS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MsC2A-VMUnet | Multimedia Systems (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/wu501-CPU/MsC2A-VMUnet) |
| 2026 | MSM-Diff | EAAI (Elsevier) | Segmentation - Diffusion | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MSSMamba | Pattern Analysis and Applications (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/JSJ515-Group/MSSMamba) |
| 2026 | Multi-Freq Conv-Mamba | EAAI (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MVM-UNet | BSPC (Elsevier) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/LIXUEGUANG002/MVM-UNet) |
| 2026 | NexMamba | BSPC (Elsevier) | Segmentation | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/JSJ515-Group/NexMamba) |
| 2026 | REFORMamba-Unet | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SAM-GPT | IJCAI | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SAMba-UNet | ICIP (IEEE) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/CodeHarcourt/SAMba-UNet) |
| 2026 | SCM-UNet | Digital Signal Proc. | Segmentation - Pure | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SegEO Mamba | Machine Vision and Applications (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ZeKey780/SegEO) |
| 2026 | SegMamba-V2 | IEEE TMI | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ge-xing/SegMamba) |
| 2026 | SFMU | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SGS-Mamba | IEEE TRPMS | Segmentation | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/Shelshan/SGS-Mamba) |
| 2026 | SliceMamba | IEEE JBHI | Segmentation - Pure | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SPMamba | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SPOT-Net | BHI (IEEE) | Segmentation - Pure | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/razanharith/SPOT-Net) |
| 2026 | SRMA-Mamba | MICCAI/LNCS (Springer) | Segmentation | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/JunZengz/SRMA-Mamba) |
| 2026 | SSM-DTNet | MICCAI/LNCS (Springer) | Semi-supervised Seg. | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Switch-UMamba | Medical Image Analysis | Segmentation - Hybrid | ![Announced](https://img.shields.io/badge/Announced-orange?style=flat-square) |
| 2026 | Symmetry-Scan Mamba | Pattern Recognition | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SynMamba | MICCAI/LNCS (Springer) | Segmentation | ![Announced](https://img.shields.io/badge/Announced-orange?style=flat-square) |
| 2026 | TexFM-Net | MICCAI/LNCS (Springer) | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | TriMamba-UNet | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | TvaraNet | IJCAI | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | UCA-Net | IEEE JBHI | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/razanharith/UCA-MNet) |
| 2026 | UlikeMamba | Pattern Recognition | Segmentation - Pure | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | UMC-FM | MICCAI/LNCS (Springer) | Semi-supervised Seg. | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | UNet-SAMLA | Scientific Reports (Nature) | Segmentation - Pure | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | VGM-UNet | Neural Networks | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | VM-MCA Net | Pattern Recognition | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | VM-NeXT UNet | MICCAI/LNCS (Springer) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Wavelet SF-Mamba | IEEE JBHI | Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | WMFU-Net | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | Accurate 3D Segmentation | IEEE ISBI | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/LucaLumetti/TamingMambas) |
| 2025 | CAMS | WACV (IEEE) | Segmentation - Pure | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/kabbas570/CAMS-Net) |
| 2025 | CNN-Mamba Hybrid | Applied Sciences (MDPI) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | DCMamba | IEEE TMI | Semi-supervised Seg. | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ShumengLI/DCMamba) |
| 2025 | DGFE-Mamba | Journal of Bionic Engineering | Segmentation - Pure | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | Dual-Domain Mamba | ESWA (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | ECM-TransUNet | BSPC (Elsevier) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/lcjtk/ECM-TransUNet-main) |
| 2025 | FMamba | IEEE TIM | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | GI-MambaNet | Neurocomputing | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | H-vmunet | Neurocomputing | Seg. - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/wurenkai/H-vmunet) |
| 2025 | KM-UNet | PeerJ Comp. Sci. | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/2760613195/KM_UNet) |
| 2025 | LVM-UNet | EAAI (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MAFUNet | Im. Vis. Comp. (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | Mamba-Cross | KBS (Elsevier) | Unsupervised Segmentation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | Mamba-Sea | IEEE TMI | Domain Generalization | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/orange-czh/Mamba-Sea) |
| 2025 | Mamba-UNet++ | IEEE ISBI | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MambaDiff | IEEE TIP | Segmentation - Diffusion | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/yuliu316316/MambaDiff) |
| 2025 | MambaSAM | IEEE JBHI | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MBM-UNet | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MedVKAN | BSPC (Elsevier) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/beginner-cjh/MedVKAN) |
| 2025 | MM-UNet | MICCAI (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/bxie9/MM-UNet) |
| 2025 | MobileViM | IEEE JBHI | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/anthonyweidai/MobileViM_3D) |
| 2025 | MsM-DPM | IEEE Trans. Cybernetics | Segmentation - Diffusion | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MSM-UNet | ESWA (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MSV-Mamba | IEEE TCSS | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | PUNet | Scientific Reports (Nature) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | SFMa-Unet | ICASSP (IEEE) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/Chorda-agent/SFma-Unet) |
| 2025 | SK-VM++ | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | SMFMamba | ESWA (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | Taming Mambas | IEEE Access | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/LucaLumetti/TamingMambas) |
| 2025 | TK-Mamba | arXiv | Segmentation - KAN/Text | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/yhy-whu/TK-Mamba) |
| 2025 | UD-Mamba | arXiv | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | VMAXL-UNet | Scientific Reports (Nature) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | VMKLA-UNet | Scientific Reports (Nature) | Segmentation - KAN | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/wellord724/VMKLA-UNet) |
| 2025 | WTP-MILA-UNet | BSPC (Elsevier) | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | HC-Mamba | arXiv | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | LightM-UNet | arXiv | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/MrBlankness/LightM-UNet) |
| 2024 | LMa-UNet | CoRR | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/wjh892521292/LMa-UNet) |
| 2024 | Mamba-HUNet | LSMS (Springer) | Segmentation - Pure | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | Mamba-UNet | arXiv | Segmentation - Pure | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ziyangwang007/Mamba-UNet) |
| 2024 | P-Mamba | arXiv | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | ProMamba | arXiv | Segmentation - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | SegMamba | MICCAI (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ge-xing/SegMamba) |
| 2024 | Semi-Mamba-UNet | KBS (Elsevier) | Other Learning Types | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ziyangwang007/Mamba-UNet) |
| 2024 | Swin-UMamba | MICCAI (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/JiarunLiu/Swin-UMamba) |
| 2024 | T-Mamba | arXiv | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/isbrycee/T-Mamba) |
| 2024 | TM-UNet | arXiv | Segmentation - Pure | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | U-Mamba | arXiv | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/bowang-lab/U-Mamba) |
| 2024 | UltraLight VM-UNet | Patterns (Elsevier) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/wurenkai/UltraLight-VM-UNet) |
| 2024 | ViM-UNet | MIDL | Segmentation - Pure | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/constantinpape/torch-em) |
| 2024 | ViM4Path | CVPR (IEEE) | Other Learning Types | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/AtlasAnalyticsLab/Vim4Path) |
| 2024 | Vivim (Video) | arXiv | Segmentation - Pure | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/scott-yjyang/Vivim) |
| 2024 | VM-UNet | ACM TOMM | Segmentation - Pure | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/JCruan519/VM-UNet) |
| 2024 | VM-UNET-V2 | ISBRA (Springer) | Segmentation - Hybrid | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/nobodyplayer1/VM-UNetV2) |
| 2024 | Weak-Mamba-UNet | IEEE TBME | Other Learning Types | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ziyangwang007/Weak-Mamba-UNet) |

### Diagnostic and Prognostic Analysis

*28 methods*

| Year | Method | Venue | Category | Code |
|---|---|---|---|---|
| 2026 | ALR-Mamba | BSPC (Elsevier) | Prediction / MIL | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Brain-TM | MICCAI/LNCS (Springer) | Classification | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Concentric Group Mamba | MICCAI/LNCS (Springer) | Classification | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Geo-Mamba | Medical Image Analysis | Classification | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/acmlab/Geo-Mamba) |
| 2026 | GLC-MambaNet | MICCAI/LNCS (Springer) | Classification | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Hierarchical BCC Mamba | BSPC (Elsevier) | Prediction | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Lightweight Dual-stream | EAAI (Elsevier) | Classification - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MERIT | MICCAI/LNCS (Springer) | Prediction | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MS-MambaNet | BSPC (Elsevier) | Classification - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MVE-Mamba | MICCAI/LNCS (Springer) | Classification | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | N6-TreeMamba | MICCAI/LNCS (Springer) | Prediction | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | SPHARM-Mamba | MICCAI/LNCS (Springer) | Prediction | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/Shape-Lab/SPHARM-Mamba) |
| 2026 | Visual-Tabular Mamba | MICCAI/LNCS (Springer) | Multi-Modal Understanding | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | 2DMamba | CVPR (IEEE) | Classification / MIL | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/AtlasAnalyticsLab/2DMamba) |
| 2025 | CMFuse | Cluster Computing (Springer) | Classification - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | CXR-Analysis | Diagnostics (MDPI) | Classification - Analysis | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | GCNet-Mamba | ESWA (Elsevier) | Classification - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MedMambaLite | BioCAS (IEEE) | Classification - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MTTM | ICASSP (IEEE) | Classification - Hybrid | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | nnMamba | ISBI (IEEE) | Cross-Task Architecture | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/lhaof/nnMamba) |
| 2025 | Shuffle-reshuffle Mamba | Neurocomputing (Elsevier) | Multi-Modal Fusion | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | SSR-Mam2MIL | BSPC (Elsevier) | Classification / MIL | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | CMViM | arXiv | Classification | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | MambaDFuse | arXiv | Multi-Modal Understanding | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/Lizhe1228/MambaDFuse) |
| 2024 | MambaMIL | MICCAI (Springer) | Multi-Task Learning | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/isyangshu/MambaMIL) |
| 2024 | MamMIL | BIBM (IEEE) | Classification | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/Vison307/MamMIL) |
| 2024 | MedMamba | arXiv | Classification | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/YubiaoYue/MedMamba) |
| 2024 | SurvMamba | arXiv | Multi-Modal Understanding | ![No](https://img.shields.io/badge/No-red?style=flat-square) |

### Generative and Inverse Problems

*20 methods*

| Year | Method | Venue | Category | Code |
|---|---|---|---|---|
| 2026 | Cross-Mamba Fusion | ESWA (Elsevier) | Image Fusion | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Edge-Prior Mamba | ESWA (Elsevier) | Super-Resolution | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | FDPMambaFuse | Neural Networks | Image Fusion | ![Announced](https://img.shields.io/badge/Announced-orange?style=flat-square) |
| 2026 | FermatSyn | MICCAI/LNCS (Springer) | Synthesis | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/exsinger-hub/FermatSyn) |
| 2026 | MA-Mamba | MICCAI/LNCS (Springer) | Image Fusion | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Mamba Anisotropic Diffusion | MICCAI/LNCS (Springer) | Denoising | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | Sparse CT Interpolation | BSPC (Elsevier) | Reconstruction | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | TGMamba | BSPC (Elsevier) | Denoising | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | USRMamba | IEEE JBHI | Super-Resolution | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | VMAT Dose Mamba | IEEE TRPMS | Synthesis | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | wBCAM | MICCAI/LNCS (Springer) | Reconstruction | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | Medical Image Registration | IET Image Processing | Registration | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | MMR-Mamba | Medical Image Analysis | Reconstruction | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/zoujing925/MMR-Mamba) |
| 2025 | Super-Res Mamba | Pat. Rec. Lett. (Elsevier) | Super-Resolution | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | FD-Vision Mamba | arXiv | Reconstruction | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | MambaMIR | arXiv | Reconstruction | ![Withdrawn](https://img.shields.io/badge/Withdrawn-lightgrey?style=flat-square) |
| 2024 | MambaMorph | arXiv | Registration | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/Guo-Stone/MambaMorph) |
| 2024 | MD-Dose | BIBM (IEEE) | Synthesis | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/LinjieFu-U/mamba_dose) |
| 2024 | VM-DDPM | arXiv | Synthesis | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2024 | VMambaMorph | arXiv | Registration | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/ziyangwang007/VMambaMorph) |

### Emerging and Other Applications

*6 methods*

| Year | Method | Venue | Category | Code |
|---|---|---|---|---|
| 2026 | EMRRG | MICCAI/LNCS (Springer) | Report Generation | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/125zmz/EMRRG) |
| 2026 | KG-CMI | IEEE TII | Medical VQA | [![Yes](https://img.shields.io/badge/Yes-brightgreen?style=flat-square)](https://github.com/BioMedIA-repo/KG-CMI) |
| 2026 | Mamba-Transformer | Multimedia Systems (Springer) | Report Generation | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | MDCM-Net | MICCAI/LNCS (Springer) | Surgical Video | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2026 | OCS-MAMBA | MICCAI/LNCS (Springer) | Surgical Video | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| 2025 | U-Mamba/CNN/ViT | arXiv | Benchmark Analysis | ![No](https://img.shields.io/badge/No-red?style=flat-square) |

---

## 5. Benchmark reporting

Published Synapse numbers circulate widely through third-party comparison tables, and a model is often listed on a benchmark its own paper never used. In the survey, every reported value is attributed to the publication that measured it, and a value we could not trace is left blank rather than carried forward. Three models commonly listed on Synapse (U-Mamba, SegMamba, MambaVesselNet++) report no Synapse result in their own papers.

Two controlled re-evaluations are the appropriate evidence for cross-architecture claims, since both retrain the families under one protocol and both find the reported advantages narrow: Kazaj et al. (2025) and Alharith et al. (2026).

---

## 6. Citation

```bibtex
@article{alharith2026visionmamba,
  title   = {Vision Mamba Architectures for Medical Image Analysis: A Comprehensive
             Survey on Methodologies, Taxonomy, Benchmarks, and Future Directions},
  author  = {Alharith, Razan and Zhang, Jiashu and Ibrahim, Ashraf Osman and
             Qasim, Kaleem Ullah and Al-Huda, Zaid and Zhao, Haiquan},
  journal = {ACM Computing Surveys},
  year    = {2026}
}
```

Corrections and additions are welcome: please open an issue or a pull request with the paper, the venue and a link to the code if there is one.
