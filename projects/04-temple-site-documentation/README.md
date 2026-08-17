# Temple Site Photogrammetry and Cross-Section Documentation

![Textured reconstruction of the archaeological site](images/cover.jpg)

## Overview

This case study documents the photogrammetric reconstruction of the Temple of Asclepius from a provided outdoor image dataset. The project focused on reconstruction-region control, mesh repair, model optimisation, texturing, and the production of cross-sections for further CAD or GIS use.

## Project Summary

| Item                        | Details                              |
| --------------------------- | ------------------------------------ |
| Data source                 | Provided course image dataset        |
| Reconstruction software     | RealityScan                          |
| Web optimisation            | MeshLab and Blender                  |
| Camera distortion model     | Brown4 with Tangential 2             |
| Initial mesh                | Approximately 12.4 million triangles |
| RealityScan simplified mesh | Approximately 6.2 million triangles  |
| Web-optimised mesh          | Approximately 400,000 faces          |
| Web texture                 | 4K JPEG                              |
| Final format                | GLB                                  |
| Final model size            | Approximately 33.4 MB                |
| Vertical section interval   | 1 m                                  |
| Horizontal section interval | 0.20 m                               |

## Workflow

1. Imported and aligned the outdoor image dataset.
2. Applied the Brown4 with Tangential 2 distortion model.
3. Set the ground plane and adjusted the reconstruction region.
4. Rebuilt the model after the first reconstruction contained missing geometry.
5. Removed unnecessary surrounding mesh.
6. Simplified, unwrapped, and textured the model.
7. Generated vertical and horizontal cross-sections.
8. Exported the cross-sections as DXF files.
9. Prepared a lightweight GLB version for online presentation.

## Cross-Section Documentation

### Vertical Sections

![Vertical cross-sections](images/vertical-cross-sections.jpg)

Vertical sections were generated at 1 m intervals to describe the site’s changing terrain and architectural remains.

### Horizontal Sections

![Horizontal cross-sections](images/horizontal-cross-sections.jpg)

Horizontal sections were generated at 0.20 m intervals and exported as DXF files for potential use in AutoCAD or GIS.

## Key Decisions

The first mesh contained a significant hole because the reconstruction region did not fully include the lowest areas of the site. Expanding the bounding box and rebuilding the mesh produced a more complete result.

Some low-quality texture remained near one corner of the model. This area was retained because removing it would have damaged the overall structural completeness of the site.

## Final Model

[Download the optimised GLB model](model/temple-site.glb)

The original exported OBJ was approximately 707.5 MB. Mesh simplification and texture optimisation reduced the web version to approximately 33.4 MB.

## Limitations

* The source images were provided for coursework and are not redistributed.
* The original RealityScan project was not retained.
* Some peripheral geometry and texture artefacts remain.
* The web model is simplified from the full-resolution reconstruction.

## Data and Rights

This repository contains selected result images, workflow documentation, and an optimised reconstruction. The provided source image dataset is not included.
