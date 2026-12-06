# Changelog

How this study changed over time. Full details, with the effect of every change on the results, are in Appendix E of the paper.

## Planned next steps
- Vision Transformer models, to test whether the same confounders appear.
- External validation on data from other institutions.
- More seeds and cross-validation, especially for the chest X-ray analysis.
- Remove-and-retrain (ROAR) tests of whether highlighted regions are really used.

## R5 — 27 November 2026 (reference completed 3 December 2026)
- Discussion now compares the results with earlier studies that interpret errors from heatmaps, and states what is new.
- Conclusion now states why the results matter, open questions and future work.
- New references added; related-work table extended.

## R4 — November 2026
- SIIM-ACR described as a pre-specified replication with image-level inference (no patient identifiers in the release).
- Wording of the location prior, the DenseNet121 result and the deletion test made more precise; external validity added as a limitation.

## v5 analysis — November 2026
- Analysis plan for SIIM-ACR frozen with a SHA-256 hash on 12 November 2026, before training.
- Added: SIIM-ACR pneumothorax replication, DenseNet121 on brain MRI, patient-level bootstrap, the absolute map |S| and positive share, inpainting as a second deletion infill, three centre-prior widths, MD5 duplicate checks.
- Brain MRI difference no longer significant with the patient-level bootstrap; border-reliance finding withdrawn after adjustment.

## v4 analysis — first review round
- Added: lesion-size adjustment, per-class comparisons, Grad-CAM++ and conv4 maps, model-randomisation sanity check, Integrated Gradients, occlusion, deletion test, equivalence tests, dataset location prior.

## v3 — stronger models
- Stronger training for dermoscopy (384 px, conv4 + conv5) and ChestX-ray14 (conv4 + conv5).

## v2 — corrected pipeline
- Correct input scaling, real two-stage fine-tuning, patient-level splits with annotated images held out, fixed explanation target, energy-inside-lesion metric, three seeds.
- figshare brain MRI added (the Kaggle brain MRI set has no tumour masks).

## v1 — first version
- Single seed, predicted-class target and IoU. Reported a 24-fold difference between correct and misclassified chest X-rays that disappeared after the corrections in v2.
