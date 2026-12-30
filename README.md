# UFA_toolbox

## Description

The UFA toolbox is a MATLAB toolbox running on the Ubuntu system, which calls the Linux shell scripts and Python scripts to complete the whole analysis pipeline. It was developed by Gaoxing Zheng. We are very grateful to Prof. He Wang for his technical guidance in multi-modal MRI preprocessing and post-processing. We also thank Prof. Xin Wang and Prof. Jing Ding for providing a good hardware and software platform as well as clinical resources. 

![](UFA_Figure1.png)

The UFA toolbox is designed for multimodal magnetic resonance imaging (MRI) analysis of brain white matter diseases. It enables the automatic extraction of WMHs and establishes an automatic tracking and quantification scheme for superficial U-fibers, helping clinicians combine the T2 FLAIR image and DWI information to understand the white matter lesions with different etiologies. It may help clinicians to identify early white matter damage that is not visible to the naked eye on T2 FLAIR images.

![](UFA_Figure2.png)

## Requirements

The following table lists the open-source tools that need to be installed in advance to successfully use the UFA toolbox (Table 1). We have detailed instructions on how to successfully install the required open-source tools and how to successfully use the UFA toolbox in the ‘UFA_toolbox_tutorial.pdf’ file.

Table 1 | A list of neuroimaging tools required for successful use of the UFA toolbox.

|  Toolbox   |                      Website                      |   Platform    |                    Usage                    |
| :--------: | :-----------------------------------------------: | :-----------: | :-----------------------------------------: |
|    CNS     |         https://github.com/cheba-nil/CNS          |    Matlab     |               WMH extraction                |
|   SPM12    | https://www.fil.ion.ucl.ac.uk/spm/software/spm12/ |    Matlab     |           Required by CNS toolbox           |
|    FSL     |      https://fsl.fmrib.ox.ac.uk/fsl/fslwiki       |       /       |     Registration module in FSL ‘flirt’      |
|    ANTs    |           http://stnava.github.io/ANTs/           |       /       | N4 bias field correction in ANTs are needed |
| FastSurfer |       https://github.com/Deep-MI/FastSurfer       |    Python     |          T1 cortical segmentation           |
|    WMA     | https://github.com/SlicerDMRI/whitematteranalysis |    Python     |        White matter fiber clustering        |
| 3D Slicer  |              https://www.slicer.org/              | Linux version |            Required by WMA tool             |
| FreeSurfer |        https://surfer.nmr.mgh.harvard.edu/        |       /       |          T1 cortical segmentation           |
|  MRtrix3   |              https://www.mrtrix.org/              | Linux version |              dMRI tractography              |

The recommended computer configurations are listed below (Table 2).

Table 2 | Software and hardware configurations are required for the accelerated calculation.
Abbreviations: HDD -- Hard disk drive.  

![](Table_2.png)

## Step-by-Step tutorial

For detailed step-by-step tutorials, please see the "UFA_toolbox_tutorial.pdf" to correctly use our UFA toolbox!
Please cite our paper (https://dx.doi.org/10.21037/qims-23-847) if these codes are helpful in your study!

### UFA toolbox download link （latest version: 2026-12-29）

For Chinese users, you can download the UFA toolbox from BaiduNet Disk (link: https://pan.baidu.com/s/1nSwxoQtRrrbeiO3-bQis0w; password: v9uw).
For foreign users, you can download the UFA toolbox from Google Drive ([https://drive.google.com/file/d/10YxS9E-9rfcaU8gxjESptcCkjolkgJsW/view?usp=sharing](https://drive.google.com/file/d/10YxS9E-9rfcaU8gxjESptcCkjolkgJsW/view?usp=sharing)).

## Changelog

### 2026-12-29 — Corrected WMH cluster counts for lAAML and rPATMP

The counting error originated in UBO Detector's WMH scripts. UFA inherited the same coding oversight in all five scripts bundled under `plugin/CNS_modified/`.

In the upstream revisions linked below, the `lAAML` total used the right AAML counter, and the `rPATMP` total used the left PATMP counter. Depending on cluster order, this could inflate or reduce either total. All five scripts in UFA now increment each territory's own counter.

```text
plugin/CNS_modified/
└── WMH_extraction/
    ├── WMHextraction/
    │   ├── WMHextraction_kNNdiscovery_Step3.sh
    │   └── WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh
    ├── cmd/
    │   └── manEdt/
    │       └── WMHext_reSegAftEdt.sh
    ├── rext_probThr/
    │   └── reSeg_reCal.sh
    └── rext_PVmag/
        └── reSegNewPVmag.sh
```

Each pair of line numbers lists `lAAML` first and `rPATMP` second. The UFA links show the corrections. The upstream links show the original assignments at the specified commits.

| Script | UFA (fixed) | JiyangJiang/CNS (`dd720fd5`) | cheba-nil/CNS (`e10b67cd`) |
|---|---:|---:|---:|
| `WMHextraction_kNNdiscovery_Step3.sh` | [1034](plugin/CNS_modified/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3.sh#L1034) / [1089](plugin/CNS_modified/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3.sh#L1089) | [1111](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3.sh#L1111) / [1166](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3.sh#L1166) | [1021](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3.sh#L1021) / [1076](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3.sh#L1076) |
| `WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh` | [474](plugin/CNS_modified/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh#L474) / [529](plugin/CNS_modified/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh#L529) | [461](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh#L461) / [516](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh#L516) | [461](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh#L461) / [516](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/WMHextraction/WMHextraction_kNNdiscovery_Step3_5_NoI_count.sh#L516) |
| `WMHext_reSegAftEdt.sh` | [1105](plugin/CNS_modified/WMH_extraction/cmd/manEdt/WMHext_reSegAftEdt.sh#L1105) / [1160](plugin/CNS_modified/WMH_extraction/cmd/manEdt/WMHext_reSegAftEdt.sh#L1160) | [1092](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/cmd/manEdt/WMHext_reSegAftEdt.sh#L1092) / [1147](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/cmd/manEdt/WMHext_reSegAftEdt.sh#L1147) | [1092](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/cmd/manEdt/WMHext_reSegAftEdt.sh#L1092) / [1147](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/cmd/manEdt/WMHext_reSegAftEdt.sh#L1147) |
| `reSeg_reCal.sh` | [1089](plugin/CNS_modified/WMH_extraction/rext_probThr/reSeg_reCal.sh#L1089) / [1144](plugin/CNS_modified/WMH_extraction/rext_probThr/reSeg_reCal.sh#L1144) | [1076](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/rext_probThr/reSeg_reCal.sh#L1076) / [1131](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/rext_probThr/reSeg_reCal.sh#L1131) | [1076](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/rext_probThr/reSeg_reCal.sh#L1076) / [1131](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/rext_probThr/reSeg_reCal.sh#L1131) |
| `reSegNewPVmag.sh` | [1095](plugin/CNS_modified/WMH_extraction/rext_PVmag/reSegNewPVmag.sh#L1095) / [1150](plugin/CNS_modified/WMH_extraction/rext_PVmag/reSegNewPVmag.sh#L1150) | [1082](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/rext_PVmag/reSegNewPVmag.sh#L1082) / [1137](https://github.com/JiyangJiang/CNS/blob/dd720fd5a66d82951516b533952c2775dca34df2/WMH_extraction/rext_PVmag/reSegNewPVmag.sh#L1137) | [1082](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/rext_PVmag/reSegNewPVmag.sh#L1082) / [1137](https://github.com/cheba-nil/CNS/blob/e10b67cd32a00b5973545247a03fe27c03ee99b6/WMH_extraction/rext_PVmag/reSegNewPVmag.sh#L1137) |

This fix leaves WMH segmentation, volumes, and size-specific counts unchanged. To check earlier results, compare `lAAML_WMHnoc_total` and `rPATMP_WMHnoc_total` with the sum of the four size categories (`punctuate`, `focal`, `medium`, and `confluent`) for the same territory and run.

### 2026-12-29 — WMH plots and Word report export

- [UFA_Bihemisphere_plot.m](UFA_Bihemisphere_plot.m) preserves the original magnitudes for both hemispheres and uses a symmetric scale in Figures 3–6.
- [UFA_WMHplot_lobe.m](UFA_WMHplot_lobe.m) matches the left and right vertical scales within each of Figures 7 and 8. It corrects the cluster count labels in Figures 2, 7 and 8 and the legend for confluent lesions (≥ 50.625 mm³ on the standard 1.5 mm grid). Figure 7 now has extra space below the plot to prevent label clipping during export.
- [UFA_Export_Word.m](UFA_Export_Word.m) exports and closes only the eight WMH figures and three U-fiber figures created for the current report. This prevents images from earlier reports from appearing in the new report and keeps previously open figures intact. WMH Figures 7 and 8 retain their original aspect ratios in Word.

To update previously exported figures and reports, regenerate them from each participant's verified results.

### 2026-12-14 — FSL cluster compatibility for CNS

Updated all five CNS scripts that call FSL's clustering tool for WMH analysis. The change covers automatic segmentation and quantification, standalone lesion counting, and reanalysis after manual edits or changes to the periventricular distance or probability threshold.

The scripts first look for `$FSLDIR/bin/fsl-cluster`, the [name introduced in FSL 6.0.6](https://fsl.fmrib.ox.ac.uk/fsl/docs/statistics/cluster.html). If it is unavailable, they check `$FSLDIR/bin/cluster` for older installations. If neither file is executable, the script reports an error and stops.

Segmentation thresholds, output formats, and connectivity settings are unchanged. Standalone lesion counting retains 18-connectivity, and the other four scripts retain 26-connectivity.

## Contact

If you have any questions, please send the email to gaoxing.zheng@utsouthwestern.edu.

## Reference

[1]	JIANG J, LIU T, ZHU W, et al. UBO detector–a cluster-based, fully automated pipeline for extracting white matter hyperintensities [J]. Neuroimage, 2018, 174: 539-49.

[2]	ASHBURNER J, BARNES G, CHEN C-C, et al. SPM12 manual [J]. Wellcome Trust Centre for Neuroimaging, London, UK, 2014, 2464(4).

[3]	JENKINSON M, BECKMANN C F, BEHRENS T E, et al. Fsl [J]. Neuroimage, 2012, 62(2): 782-90.

[4]	AVANTS B B, TUSTISON N, SONG G. Advanced normalization tools (ANTS) [J]. Insight j, 2009, 2(365): 1-35.

[5]	HENSCHEL L, CONJETI S, ESTRADA S, et al. Fastsurfer-a fast and accurate deep learning-based neuroimaging pipeline [J]. NeuroImage, 2020, 219: 117012.

[6]	FEDOROV A, BEICHEL R, KALPATHY-CRAMER J, et al. 3D Slicer as an image computing platform for the Quantitative Imaging Network [J]. Magnetic resonance imaging, 2012, 30(9): 1323-41.

[7]	FISCHL B. FreeSurfer [J]. Neuroimage, 2012, 62(2): 774-81.

[8]	TOURNIER J-D, SMITH R, RAFFELT D, et al. MRtrix3: A fast, flexible, and open software framework for medical image processing and visualization [J]. Neuroimage, 2019, 202: 116137.

[9]	HSU C C H, CHONG S T, KUNG Y C, et al. Integrated diffusion image operator (iDIO): A pipeline for automated configuration and processing of diffusion MRI data [R]: Wiley Online Library, 2023.

[10]	SMITH S M, JENKINSON M, WOOLRICH M W, et al. Advances in functional and structural MR image analysis and implementation as FSL [J]. Neuroimage, 2004, 23: S208-S19.

[11]	HENSCHEL L, KüGLER D, REUTER M. FastSurferVINN: Building resolution-independence into deep learning segmentation methods—A solution for HighRes brain MRI [J]. NeuroImage, 2022, 251: 118933.

