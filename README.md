# Lightbox demo data

Three public Xenium skin sections, prepared for [Lightbox](https://github.com/Spatial-Innovation-Team/lightbox), so
anyone can try it without their own data.

**Open the demo** (once the Lightbox website is live): https://spatial-innovation-team.github.io/lightbox/?samplesheet=https://luisheinzlmeier.github.io/lightbox-demo/samplesheet.csv

Any Lightbox page opens it with `?samplesheet=https://luisheinzlmeier.github.io/lightbox-demo/samplesheet.csv`.

## What is here

| Section | Segmentations | Cells (vendor / proseg / cellpose) |
|---|---|---|
| Skin_A1 | vendor | 42,696 / – / – |
| Skin_A2 | vendor, proseg, cellpose | 60,634 / 59,889 / 76,625 |
| Skin_C1 | vendor, proseg, cellpose | 20,686 / 20,509 / 95,746 |

- `samplesheet.csv`: one row per section (`id`, `path` relative to the CSV, metadata columns).
- `sdata/<section>/`: only the parts of each SpatialData that Lightbox reads, written by Lightbox's
  `scripts/export_viewer_data.py`: the 128x128 viewer images and the per-cell tables (QC metrics, gene counts,
  precomputed buckets). Images, labels, transcripts and cell shapes are left out. About 66 MB in all (4,000 files).
- `sdata/<section>/viewer_repr.txt`: `print(sdata)` of the section's full SpatialData (with the RFC 6 names; the
  Zarr store as its folder name only), shown in Lightbox's (i) panel. It lists the elements left out here too.

How they were made:

Names follow [RFC 6](https://github.com/LuisHeinzlmeier/spatialdata-spec/blob/main/rfcs/0006-segmentation-qc.md)
(multiple segmentations in one SpatialData): per segmentation `<method>`, the table `table_<method>` annotates the
shapes `cell_boundaries_<method>` (`region_key` "region", `instance_key` "cell_id", cell IDs as strings).

- **vendor:** the cell segmentation of the original Xenium output.
- **proseg:** [proseg](https://github.com/dcjones/proseg) on the transcripts, imported with `xeniumranger import-segmentation`.
- **cellpose:** Cellpose-SAM with default settings on the DAPI image (nuclei only, not expanded), imported the same way.
  It over-segments these sections. It is kept as it is, because it shows how Lightbox reveals a weak segmentation.
- Per-cell QC metrics from SpoQC, run separately on each segmentation; then
  Lightbox's `scripts/precompute_viewer.py` over all three sections together.

## Source and licence

The data is derived from:

> Zhang, He (2025). *Non-diabetic vs. diabetic human spatial data set* [Data set]. Zenodo.
> https://doi.org/10.5281/zenodo.17508360

licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). Sections ROI_A1, ROI_A2 and ROI_C1 of
dataset 10392-JF are shown here as Skin_A1, Skin_A2 and Skin_C1. Changes: re-segmentation (proseg, cellpose), QC
metrics and precomputed viewer data added, and everything Lightbox doesn't read left out.

These derived files are shared under the same licence, CC-BY-4.0 (see [LICENSE](LICENSE)). Please cite the original
dataset (see [CITATION.cff](CITATION.cff)) when you use them.
