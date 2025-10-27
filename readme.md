# Tutorial: Processing the Destrieux (aparc.a2009s) Atlas Gene Expression Matrix with ABAGEN

**ABAGEN** is a Python package designed to map microarray gene expression data from the **Allen Human Brain Atlas (AHBA)** onto standardized brain atlases, producing region-wise gene expression matrices for use in neuroscience analyses.

This tutorial demonstrates how to use `abagen` to process the **Destrieux (aparc.a2009s)** atlas, covering both the main workflow and common error fixes encountered during processing.



## Data Overview

This folder contains all files required for constructing and validating the **Destrieux (aparc.a2009s)**-based gene expression matrix using `abagen`.

| File | Description |
|------|--------------|
| **lh.aparc.a2009s.annot / rh.aparc.a2009s.annot** | Original FreeSurfer annotation files for the left and right hemispheres. |
| **lh.aparc.a2009s.label.gii / rh.aparc.a2009s.label.gii** | Converted GIFTI label files compatible with `abagen`. |
| **lh.aparc.a2009s_ordered.label.gii / rh.aparc.a2009s_ordered.label.gii** | Reordered label files with continuous region IDs (1–150). |
| **lh.surf.gii / rh.surf.gii** | Surface geometry files (fsaverage5 resolution), converted from `.pial` using `mris_convert`. |
| **aparc_a2009s_info.csv** | Region information extracted from `.annot` (may include duplicate IDs). |
| **aparc_a2009s_info_updated.csv** | Cleaned version with continuous region IDs and hemisphere mapping. |
| **gene_expression_data.csv** | Final region × gene expression matrix generated using `abagen.get_expression_data()`. |
