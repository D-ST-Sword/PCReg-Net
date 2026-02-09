# PCReg-Net

**Progressive Contrast Registration for High-Fidelity Bidirectional Photoacoustic Microscopy Alignment**

## Coming Soon

This repository contains the official implementation of **PCReg-Net**, a progressive contrast-guided registration framework for bidirectional OR-PAM alignment.

The code, pretrained models, and datasets will be released upon publication of the paper.

## Overview

High-speed optical-resolution photoacoustic microscopy (OR-PAM) with bidirectional raster scanning doubles imaging speed but introduces coupled domain shift and geometric misalignment between forward and backward scan lines. PCReg-Net addresses this through a coarse-to-fine alignment framework consisting of four lightweight modules:

1. **Registration U-Net** for initial coarse alignment
2. **Reference Feature Extractor** capturing multi-scale structural cues
3. **Multi-Scale Contrast Module** identifying residual misalignment
4. **Refinement U-Net with Feature Injection** producing high-fidelity output

## Highlights

- Achieves **NCC = 0.983**, **SSIM = 0.982**, **PSNR = 46.96 dB** on OR-PAM-Reg-4K benchmark
- Surpasses the state-of-the-art by **over 14 dB** in PSNR
- Real-time inference at **141 FPS** with only **2.56M** parameters
- Proposes novel temporal evaluation metrics (**TNCC** and **TNCG**) for reference-free inter-frame consistency assessment

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{pcregnet2026,
  title={Progressive Contrast Registration for High-Fidelity Bidirectional Photoacoustic Microscopy Alignment},
  author={Anonymous},
  booktitle={MICCAI},
  year={2026}
}
```

## License

This project will be released under the [MIT License](LICENSE).
