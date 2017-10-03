This section describes steps of typical data processing sessions. The description is very brief, to give you an idea about the data processing sequence. Refer to Sec. 5 for a more detailed description of each implemented data processing function.

## Analysis of a single dataset — 'from scratch'

1. Define dead-time and QSA correction parameters. Usually, these corrections are not necessary and this step can be skipped.
2. Load raw data from disk. Click on `Ask for range of planes` before loading if you want to select specific planes when loading the raw data from disk.
3. Autoscale and display plane images for all masses. Decide which mass will be used as a base mass for plane alignment during accumulation.
4. Display alignment mass. While viewing, deselect planes that should be excluded from accumulation. At the end, define the alignment region.
5. Accumulate drift-corrected images. The alignment information will be stored in a file `xyalign.mat`.
6. Autoscale and display the accumulated images to verify the alignment quality. If not satisfied with the alignment, delete the xyalign.mat file, choose a different alignment mass or alignment region and repeat steps 4+5.
7. Display accumulated masses via Output → Display masses.
8. Define expressions for ratio images. Display ratio images via Output → Display ratios.
9. Define ROIs based on a template image (mass, ratio, RGB overlay, external). If an external image is chosen as template, align it first with the nanoSIMS image. Save the ROI file to disk (recommended file name cells.mat).
10. Export the image of ROI outlines. This will automatically assign a unique identi- fication number to each ROI.
11. Display depth profiles of ratios in ROIs. Check whether ratios exhibit significant trends with depth.
12. Display ratios as images (with ROI outlines), histograms, lateral profiles, scatter plots or RGB images.
13. Classify ROIs. Save the ROI classification file to disk (recommended file name cells.dat).
14. Export ratios in ROIs in graphical and text formats.
15. Perform statistical comparison of ROIs and ROI classes for the currently analyzed dataset.
16. Export processing results in a PDF file.
17. Store settings of the current data processing session via `Output` → `Store preferences`
(recommended file name `prefs.dat`).

## Analysis of a single dataset—continuation or modification of previous analysis

1. Do steps 1+2 described in Sec. 4.1.
2. Load previously stored settings from disk (e.g. from the file `prefs.mat`) via Input
→ Load stored preferences.
3. Accumulate drift-corrected images. Alignment information stored in the xyalign.mat
file will be automatically applied.
4. Load ROIs from disk (e.g. from the file `cells.mat`).
5. Modify ROIs and ROI classification, if required.
6. Continue with steps 10–17 listed in Sec. 4.1.
