# VM-Medical

### A Curated Taxonomy of Vision Mamba Architectures for Medical Image Analysis

Vision Mamba, the adaptation of Structured State Space Models (SSMs) to non-causal 2D and 3D visual data, has emerged as a linear-complexity alternative to Transformers for medical image analysis. This repository accompanies our survey and catalogues **114 medical Vision Mamba architectures** and **28 benchmark datasets**, identified through a systematic search of five databases (January 2024 to 30 June 2026), organized by a mechanism-level taxonomy rather than by clinical task alone.

*(Companion repositories: [Concept-Based-Explanation](https://github.com/razanharith/Concept-Based-Explanation) | [efficient-medseg](https://github.com/razanharith/efficient-medseg))*

< **Last updated: 28/08/2026** >

## 1. Content

- [1. Content](#1-content)
- [2. Taxonomy](#2-taxonomy)
- [3. Surveyed Methods](#3-surveyed-methods)
  - [Medical Image Segmentation](#31-medical-image-segmentation)
  - [Diagnostic & Prognostic Analysis](#32-diagnostic--prognostic-analysis)
  - [Generative & Inverse Problems](#33-generative--inverse-problems)
  - [Emerging & Other Applications](#34-emerging--other-applications)
- [4. Datasets](#4-datasets)
- [5. Citation](#5-citation)

## 2. Taxonomy

We organize the surveyed literature into **four macro streams**, each split into finer sub-categories by mechanism (how a model resolves the non-causality of 2D/3D medical data), not by clinical task alone.

```
Mamba-based Medical Image Analysis
├── A. Medical Image Segmentation
│   ├── Pure SSM / Mamba          (e.g., VM-UNet, Mamba-HUNet, CAMS)
│   ├── Hybrid Architectures       (e.g., U-Mamba, UltraLight VM-UNet, UCA-Net)
│   └── Alternative Learning       (e.g., Weak-Mamba-UNet, Semi-Mamba-UNet)
├── B. Diagnostic & Prognostic Analysis
│   ├── Classification (MIL / WSI) (e.g., MamMIL, MedMamba, GCNet-Mamba)
│   └── Multi-Task & Multi-Modal   (e.g., nnMamba, SurvMamba, MambaDFuse)
├── C. Generative & Inverse Problems
│   ├── Synthesis & Reconstruction (e.g., MD-Dose, VM-DDPM, MambaMIR)
│   └── Registration               (e.g., MambaMorph, VMambaMorph)
└── D. Emerging & Other Applications
    ├── Medical NLP                (e.g., ClinicalMamba)
    └── Reviews & Benchmarks        (e.g., Survey-Mamba)
```

## 3. Surveyed Methods

**114 methods**, grouped by the taxonomy above and sorted newest first. `Code` links to the authors' official public repository where released.

### Medical Image Segmentation

*80 methods*

| Year | Method | Venue | Category | Organ | Modality | Code |
|------|--------|-------|----------|-------|----------|------|
| 2026 | ABE-Mamba | ESWA (Elsevier) | Few-shot Segmentation | Multi-organ | CT, MRI (3D) | No |
| 2026 | CMS-UNet | BSPC (Elsevier) | Segmentation - Hybrid | Lung | CT (2D/3D) | No |
| 2026 | [DB-MSMUNet](https://arxiv.org/abs/2601.04676) | arXiv | Segmentation - Hybrid | Pancreas | CT (2D/3D) | No |
| 2026 | GPSAFormer | BSPC (Elsevier) | Segmentation - Hybrid | Multi-organ | Multi (2D) | [Yes](https://github.com/shandian9876/TransUNETR) |
| 2026 | [Mamba VesselNet++](https://doi.org/10.1145/3757324) | ACM TOMM | Segmentation - Hybrid | Multi-organ | Multi (2D) | No |
| 2026 | MCF-Net | BSPC (Elsevier) | Segmentation - Hybrid | Tooth | CBCT (3D) | No |
| 2026 | MCM-UNet | BSPC (Elsevier) | Segmentation - Hybrid | Skin | Dermatologic (2D) | No |
| 2026 | [MedMamba](https://doi.org/10.1016/j.bspc.2025.108363) | BSPC (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI, Fundus | No |
| 2026 | MNSG-Net | BSPC (Elsevier) | Segmentation - Hybrid | Spine (Lumbar) | MRI (2D) | [Yes](https://github.com/ViolentLittleHead/MNSG-Net) |
| 2026 | MS-UMamba | CCIS (Springer) | Segmentation - Hybrid | Fetal Abdomen | Ultrasound (2D) | No |
| 2026 | [MsC2A-VMUnet](https://doi.org/10.1007/s00530-025-02090-z) | Multimedia Systems (Springer) | Segmentation - Hybrid | Multi-organ | Multi (2D) | [Yes](https://github.com/wu501-CPU/MsC2A-VMUnet) |
| 2026 | MSM-Diff | EAAI (Elsevier) | Segmentation - Diffusion | Multi-organ | CT, MRI (2D) | No |
| 2026 | [MSSMamba](https://doi.org/10.1007/s10044-025-01602-x) | Pattern Analysis and Applications (Springer) | Segmentation - Hybrid | Multi-organ | CT, MRI, Fundus (2D) | [Yes](https://github.com/JSJ515-Group/MSSMamba) |
| 2026 | MVM-UNet | BSPC (Elsevier) | Segmentation - Hybrid | Eye | Retinal Fundus (2D) | No |
| 2026 | REFORMamba-Unet | BSPC (Elsevier) | Segmentation - Hybrid | Lung | CTPA (3D) | No |
| 2026 | [SCM-UNet](https://doi.org/10.1016/j.dsp.2025.105550) | Digital Signal Proc. | Segmentation - Pure | Multi-organ | CT, MRI (2D) | No |
| 2026 | [SegEO Mamba](https://doi.org/10.1007/s00138-025-01738-0) | Machine Vision and Applications (Springer) | Segmentation - Hybrid | Brain, Abdomen | MRI, CT (3D) | [Yes](https://github.com/ZeKey780/SegEO) |
| 2026 | SegMamba-V2 | IEEE TMI | Segmentation - Hybrid | Multi-organ | CT, MRI (3D) | No |
| 2026 | SliceMamba | IEEE JBHI | Segmentation - Pure | Multi-organ | CT, MRI (2D) | No |
| 2026 | SPMamba | BSPC (Elsevier) | Segmentation - Hybrid | Spine | CT, MRI, X-Ray | No |
| 2026 | [Switch-UMamba](https://doi.org/10.1016/j.media.2025.103792) | Medical Image Analysis | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2026 | [UCA-Net](https://doi.org/10.1109/JBHI.2026.3708901) | IEEE JBHI | Segmentation - Hybrid | Skin | Dermatologic (2D) | [Yes](https://github.com/razanharith/UCA-MNet) |
| 2025 | Accurate 3D Segmentation | IEEE ISBI | Segmentation - Hybrid | Multi-organ | CT, MRI (3D) | No |
| 2025 | [ACM-UNet](https://arxiv.org/abs/2505.24481) | arXiv | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | CAMS | WACV (IEEE) | Segmentation - Pure | Heart | MRI (Cardiac) | [Yes](https://github.com/kabbas570/CAMS-Net) |
| 2025 | [CNN-Mamba Hybrid](https://doi.org/10.3390/app15147821) | Applied Sciences (MDPI) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | [DCMamba](https://doi.org/10.1109/TMI.2025.3601450) | IEEE TMI | Semi-supervised Seg. | Multi-organ | CT, MRI (3D) | No |
| 2025 | DGFE-Mamba | Journal of Bionic Engineering | Segmentation - Pure | Multi-organ | CT, MRI (2D) | No |
| 2025 | Dual-Domain Mamba | ESWA (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | [ECM-TransUNet](https://doi.org/10.1016/j.bspc.2024.107845) | BSPC (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | FMamba | IEEE TIM | Segmentation - Hybrid | Breast | Ultrasound (2D) | No |
| 2025 | [GI-MambaNet](https://doi.org/10.1016/j.neucom.2025.129580) | Neurocomputing | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | H-vmunet | Neurocomputing | Seg. - Hybrid | Eye, Skin, Spleen | CT, Derm., Retina | [Yes](https://github.com/renkai-wu/H-vmunet) |
| 2025 | KM-UNet | arXiv | Segmentation - Hybrid | Skin, Polyp | Derm., Endoscopy | [Yes](https://github.com/2760613195/KM_UNet) |
| 2025 | LVM-UNet | EAAI (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | MAFUNet | Im. Vis. Comp. (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | Mamba-Cross | KBS (Elsevier) | Unsupervised Segmentation | Multi-organ | CT, MRI (2D) | No |
| 2025 | Mamba-Sea | IEEE TMI | Domain Generalization | Multi-organ | CT, MRI (2D/3D) | No |
| 2025 | Mamba-UNet++ | IEEE ISBI | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | MambaDiff | IEEE TIP | Segmentation - Diffusion | Multi-organ | CT, MRI (3D) | No |
| 2025 | MambaSAM | IEEE JBHI | Segmentation - Hybrid | Multi-organ | CT, MRI, US | [Yes](https://github.com/hustvl/MambaSAM) |
| 2025 | MBM-UNet | BSPC (Elsevier) | Segmentation - Hybrid | Lung | CT (2D) | No |
| 2025 | MedVKAN | BSPC (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | [Yes](https://github.com/beginner-cjh/MedVKAN) |
| 2025 | [MM-UNet](https://arxiv.org/abs/2503.17540) | arXiv | Segmentation - Hybrid | Multi-organ | CT, MRI (3D) | No |
| 2025 | [MobileViM](https://arxiv.org/abs/2502.13524) | arXiv | Segmentation - Hybrid | Multi-organ | CT, MRI (3D) | No |
| 2025 | MsM-DPM | IEEE Trans. Cybernetics | Segmentation - Diffusion | Multi-organ | CT, MRI (3D) | No |
| 2025 | MSM-UNet | ESWA (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | [MSV-Mamba](https://arxiv.org/abs/2501.07120) | arXiv | Segmentation - Hybrid | Heart | Echocardiography (2D) | No |
| 2025 | [PUNet](https://doi.org/10.1038/s41598-025-22862-x) | Scientific Reports (Nature) | Segmentation - Hybrid | Multi-organ | Multi (2D) | No |
| 2025 | SFMa-Unet | ICASSP (IEEE) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | SK-VM++ | BSPC (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | [SMFMamba](https://doi.org/10.1016/j.eswa.2024.128156) | ESWA (Elsevier) | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | Taming Mambas | IEEE Access | Segmentation - Hybrid | Multi-organ | CT, MRI (3D) | No |
| 2025 | [TK-Mamba](https://arxiv.org/abs/2505.18525) | arXiv | Segmentation - KAN/Text | Multi-organ | CT, MRI (3D) | No |
| 2025 | [UD-Mamba](https://arxiv.org/abs/2502.02024) | arXiv | Segmentation - Hybrid | Multi-organ | CT, MRI (2D) | No |
| 2025 | [UlikeMamba](https://arxiv.org/abs/2503.19308) | arXiv | Segmentation - Pure | Multi-organ | CT, MRI (3D) | No |
| 2025 | [UNet-SAMLA](https://arxiv.org/abs/2505.15234) | arXiv | Segmentation - Pure | Multi-organ | CT, MRI (2D) | No |
| 2025 | [VMAXL-UNet](https://doi.org/10.1038/s41598-025-88967-5) | Scientific Reports (Nature) | Segmentation - Hybrid | Skin, Polyp | Derm., Endoscopy | No |
| 2025 | [VMKLA-UNet](https://doi.org/10.1038/s41598-025-97397-2) | Scientific Reports (Nature) | Segmentation - KAN | Skin, Polyp, Abdomen | Derm., Endoscopy, CT (2D) | No |
| 2025 | WTP-MILA-UNet | BSPC (Elsevier) | Segmentation - Hybrid | Liver | MRI (2D) | No |
| 2024 | [HC-Mamba](https://arxiv.org/abs/2405.05007) | arXiv | Segmentation - Hybrid | Skin, Abdominal | Dermatologic, CT (2D) | No |
| 2024 | [LightM-UNet](https://arxiv.org/abs/2403.05246) | arXiv | Segmentation - Hybrid | Liver, Chest | X-Ray, CT (2D/3D) | No |
| 2024 | LMa-UNet | CoRR | Segmentation - Hybrid | Abdominal | CT (2D/3D) | No |
| 2024 | Mamba-HUNet | LSMS (Springer) | Segmentation - Pure | Brain | MRI, CT (3D) | No |
| 2024 | [Mamba-UNet](https://arxiv.org/abs/2402.05079) | arXiv | Segmentation - Pure | Abdominal | MRI, CT (2D) | No |
| 2024 | [P-Mamba](https://arxiv.org/abs/2402.08506) | arXiv | Segmentation - Hybrid | Heart | Ultrasound (2D) | No |
| 2024 | [ProMamba](https://arxiv.org/abs/2403.13660) | arXiv | Segmentation - Hybrid | Polyp | Endoscopy (2D) | No |
| 2024 | SegMamba | MICCAI (Springer) | Segmentation - Hybrid | Multi-organ | MRI, CT (3D) | No |
| 2024 | [Semi-Mamba-UNet](https://arxiv.org/abs/2402.07245) | arXiv | Other Learning Types | Heart | MRI (2D) | No |
| 2024 | Swin-UMamba | MICCAI (Springer) | Segmentation - Hybrid | Abdominal | MRI, Endoscopy, Microscopy | No |
| 2024 | [T-Mamba](https://arxiv.org/abs/2404.01065) | arXiv | Segmentation - Hybrid | Tooth | CT (3D) | No |
| 2024 | [TM-UNet](https://arxiv.org/abs/2403.17701) | arXiv | Segmentation - Pure | Skin, Eye | Dermatologic, Retina (2D) | No |
| 2024 | [U-Mamba](https://arxiv.org/abs/2401.04722) | arXiv | Segmentation - Hybrid | Abdominal | MRI, CT (2D, 3D) | No |
| 2024 | UltraLight VM-UNet | Patterns (Elsevier) | Segmentation - Hybrid | Skin | Dermatologic (2D) | No |
| 2024 | [ViM-UNet](https://arxiv.org/abs/2404.07705) | arXiv | Segmentation - Pure | Cell | Microscopy (2D) | No |
| 2024 | ViM4Path | CVPR (IEEE) | Other Learning Types | Breast | WSIs (2D) | No |
| 2024 | [Vivim (Video)](https://arxiv.org/abs/2401.14168) | arXiv | Segmentation - Pure | Polyp, Thyroid | Endoscopy (2D) | No |
| 2024 | VM-UNet | ACM TOMM | Segmentation - Pure | Skin | Dermatologic (2D) | No |
| 2024 | VM-UNET-V2 | ISBRA (Springer) | Segmentation - Hybrid | Polyp | Endoscopy (2D) | No |
| 2024 | [Weak-Mamba-UNet](https://arxiv.org/abs/2402.10887) | arXiv | Other Learning Types | Heart | MRI (2D) | No |

### Diagnostic & Prognostic Analysis

*20 methods*

| Year | Method | Venue | Category | Organ | Modality | Code |
|------|--------|-------|----------|-------|----------|------|
| 2026 | ALR-Mamba | BSPC (Elsevier) | Prediction / MIL | Breast | Pathological WSIs (2D) | No |
| 2026 | Lightweight Dual-stream | EAAI (Elsevier) | Classification - Hybrid | Multi-organ | Multi (2D) | No |
| 2026 | MS-MambaNet | BSPC (Elsevier) | Classification - Hybrid | Lung | CT (2D) | No |
| 2025 | 2DMamba | CVPR (IEEE) | Classification / MIL | Multi-organ | Pathological WSIs | No |
| 2025 | CMFuse | Cluster Computing (Springer) | Classification - Hybrid | Brain, Skin | MRI, Derm. | No |
| 2025 | [CXR-Analysis](https://doi.org/10.3390/diagnostics15010042) | Diagnostics (MDPI) | Classification - Analysis | Heart, Lung | Chest X-ray | No |
| 2025 | GCNet-Mamba | ESWA (Elsevier) | Classification - Hybrid | Multi-organ | Multi (2D) | No |
| 2025 | [MedMambaLite](https://arxiv.org/abs/2508.05049) | arXiv | Classification - Hybrid | Multi-organ | Multi (2D) | No |
| 2025 | MTTM | ICASSP (IEEE) | Classification - Hybrid | Multi-organ | CT, MRI (3D) | No |
| 2025 | nnMamba | ISBI (IEEE) | Multi-Task Learning | Brain, Cerebellum | MRI, CT (3D) | No |
| 2025 | Shuffle-reshuffle Mamba | Neurocomputing (Elsevier) | Multi-Modal Fusion | Brain, Heart | MRI, PET, CT | No |
| 2025 | SSR-Mam2MIL | BSPC (Elsevier) | Classification / MIL | Multi-organ | Pathological WSIs (2D) | No |
| 2024 | APRICOT-Mamba | Research Square | Multi-Modal Understanding | N/A | Patient information | No |
| 2024 | [CMViM](https://arxiv.org/abs/2403.16520) | arXiv | Classification | Brain | MRI, PET (3D) | No |
| 2024 | [MambaDFuse](https://arxiv.org/abs/2404.08406) | arXiv | Multi-Modal Understanding | Brain | MRI, CT, PET, SPECT (2D) | No |
| 2024 | MambaMIL | MICCAI (Springer) | Multi-Task Learning | Multi-organ | WSIs (2D) | No |
| 2024 | MamMIL | BIBM (IEEE) | Classification | Breast | WSIs (2D) | No |
| 2024 | [MedMamba](https://arxiv.org/abs/2403.03849) | arXiv | Classification | Multi | Multi (2D) | No |
| 2024 | [PatternMamba](https://doi.org/10.1007/978-3-031-72345-6) | ICPR (Springer) | Classification / General | N/A | Multi-modal | No |
| 2024 | [SurvMamba](https://arxiv.org/abs/2404.08027) | arXiv | Multi-Modal Understanding | Multi-organ | WSIs + Genomic | No |

### Generative & Inverse Problems

*10 methods*

| Year | Method | Venue | Category | Organ | Modality | Code |
|------|--------|-------|----------|-------|----------|------|
| 2026 | Edge-Prior Mamba | ESWA (Elsevier) | Super-Resolution | Multi-organ | MRI (2D) | No |
| 2025 | Medical Image Registration | IET Image Processing | Registration | Brain | MRI (3D) | No |
| 2025 | [MMR-Mamba](https://doi.org/10.1016/j.media.2025.103549) | Medical Image Analysis | Reconstruction | Brain | MRI (2D) | [Yes](https://github.com/zoujing925/MMR-Mamba) |
| 2025 | Super-Res Mamba | Pat. Rec. Lett. (Elsevier) | Super-Resolution | Multi-organ | MRI (2D) | No |
| 2024 | [FD-Vision Mamba](https://arxiv.org/abs/2402.06378) | arXiv | Reconstruction | Esophagus, Stomach | Endoscopy (2D) | No |
| 2024 | [MambaMIR](https://arxiv.org/abs/2402.18451) | arXiv | Reconstruction | Knee, Lung, Liver | MRI, CT (2D) | No |
| 2024 | [MambaMorph](https://arxiv.org/abs/2401.13934) | arXiv | Registration | Brain | MRI, CT (3D) | No |
| 2024 | [MD-Dose](https://arxiv.org/abs/2403.08479) | arXiv | Synthesis | Abdominal | CT (2D) | No |
| 2024 | [VM-DDPM](https://arxiv.org/abs/2405.05667) | arXiv | Synthesis | Heart, Brain, Chest | MRI, X-Ray (2D) | No |
| 2024 | [VMambaMorph](https://arxiv.org/abs/2404.05105) | arXiv | Registration | Brain | CT (3D) | No |

### Emerging & Other Applications

*4 methods*

| Year | Method | Venue | Category | Organ | Modality | Code |
|------|--------|-------|----------|-------|----------|------|
| 2026 | [Mamba-Transformer](https://doi.org/10.1007/s00530-025-02103-x) | Multimedia Systems (Springer) | Report Generation | Heart, Lung | X-Ray, CT (2D) | No |
| 2025 | [Survey-Mamba](https://arxiv.org/abs/2410.02362) | arXiv | Review / Survey | N/A | Multi-modal | No |
| 2025 | [U-Mamba/CNN/ViT](https://arxiv.org/abs/2503.01306) | arXiv | Benchmark Analysis | Multi-organ | CT, MRI (3D) | No |
| 2024 | [ClinicalMamba](https://arxiv.org/abs/2403.05795) | arXiv | Medical Language Processing | N/A | Clinical notes | No |

## 4. Datasets

**29 benchmark datasets** used to validate the surveyed methods, grouped by the year they first appear in the surveyed corpus.

| Dataset | Task | Target | Notes |
|---------|------|--------|-------|
| **2026** | | | |
| MSD Pancreas | Segmentation | Pancreas | 281 CT scans; validated nnMamba's multi-task capabilities and SegMamba-V2 tri-orientated modeling. |
| CBCT Dental | Segmentation | Tooth/Root | CBCT images for 3D modeling; used in MedMamba and MCF-Net. |
| CTPA Dataset | Segmentation | Pulmonary | 3D CT Angiography for pulmonary embolism; used in REFORMamba. |
| ImageCAS | Segmentation | Coronary | CTA benchmark used for MobileViM's dimension-independent mechanism. |
| Lumbar Spine | Segmentation | Spine | MRI/CT data; validated SPMamba's hierarchical feature fusion and channel sorting. |
| BCS Liver | Segmentation | Liver | Small-sample MRI with severe deformation; used in WTP-MILA. |
| DRIVE / STARE | Segmentation | Retinal | Fundus images; validated SK-VM++ (skip-connection assist) and SCM-UNet. |
| TCGA-BRCA | Prediction | Breast | H&E WSIs for hormone status prediction and giga-pixel representation. |
| IU X-Ray | Report Gen / Class | Heart/Lung | Chest X-rays for hybrid report generation and anomaly detection. |
| Skin Lesions | Seg / Class | Skin | ISIC/PH2 used for MAFUNet (adaptive fusion), KM-UNet (KAN-Mamba), and UCA-Net (cross-scale attention). |
| Lung Tumor | Segmentation | Lung | CT scans for tumor segmentation; validated SCM-UNet. |
| **2025** | | | |
| Synapse | Segmentation | Abdomen | 30-50 CT scans; validated Mamba-Sea (domain generalization) and SK-VM++. |
| AMOS / TotalSeg | Segmentation | Multi-organ | Large-scale 3D volumes; core validation for nnMamba and SegMamba-V2. |
| FLARE22 / 23 | Segmentation | Abdomen | Used for DCMamba semi-supervised learning and Mamba-UNet++ dense connections. |
| BTCV | Segmentation | Abdomen | Multi-organ CT; validated LVM-UNet (lightweight coding) and MobileViM. |
| WORD | Segmentation | Abdomen | Whole Abdominal Organ Dataset; validated MobileViM's efficiency. |
| BraTS 2021/2023 | Seg / Reg | Brain Tumor | MRI scans; validated nnMamba (multi-task) and super-resolution Mamba. |
| LIDC-IDRI | Seg / Class | Lung Nodule | Lung CTs; used for hybrid architecture and DGFE-Mamba. |
| ACDC | Segmentation | Heart | Cardiac MRI; validated MAFUNet and Mamba-UNet++ (VSSD block). |
| MedMNIST | Classification | Multi-organ | 10-12 datasets for hardware-aware edge deployment and nnMamba classification. |
| BUSI / Dataset B | Seg / Class | Breast | Ultrasound images; validated LVM-UNet and ECM-TransUNet. |
| Kvasir / ClinicDB | Segmentation | Polyp | Endoscopy frames; validated GI-MambaNet and MAFUNet adaptive fusion. |
| **Prior** | | | |
| ADNI | Classification | Brain | NC vs. AD classification for hierarchy fusion and memory mechanisms. |
| fastMRI | Restoration | Knee/Brain | Used to validate Edge-Prior Mamba and Self-prior guided Mamba for super-resolution. |
| MSD Liver | Segmentation | Liver | Task03 of MSD; used for Mamba-Sea domain generalization tests. |
| Spine-Generic | Segmentation | Spinal Cord | Multi-center dataset; validated UNet-SAMLA and SPMamba. |
| LiTS | Segmentation | Liver | 131 CT scans; validated Dual-Domain Mamba spatial-frequency collaboration. |
| GlaS | Segmentation | Gland | Gland histology; validated KM-UNet and ECM-TransUNet edge features. |
| NIH ChestX-Ray | Classification | Lungs | Large-scale dataset for comparative analysis of architecture efficiency. |

## 5. Citation

This repository accompanies the survey *"Vision Mamba Architectures for Medical Image Analysis: A Comprehensive Survey on Methodologies, Taxonomy, Benchmarks, and Future Directions"* (Alharith et al.), currently under review at **ACM Computing Surveys**. A formal citation will be added once the paper is accepted; in the meantime, please reference this repository directly.

## Contributing

Found a missing medical Vision Mamba paper, or a broken link? Open an issue or a pull request.

## Contact

For questions about this research, contact Razan Alharith at razanalharith@my.swjtu.edu.cn.
