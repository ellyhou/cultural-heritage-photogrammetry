# Object Reconstruction from a Provided Image Dataset

![Final textured reconstruction](images/cover.jpg)

## Overview

This case study documents a complete photogrammetry workflow for reconstructing a small outdoor sculpture from a provided image dataset. The project focused on image alignment, quality assessment, real-world scaling, mesh reconstruction, geometry cleanup, texture generation, and preparation of a lightweight model for web-based presentation.

The source images were provided as course material. They are not redistributed in this repository.

## Project Summary

| Item                        | Details                         |
| --------------------------- | ------------------------------- |
| Data source                 | Provided course image dataset   |
| Reconstruction software     | RealityScan                     |
| Web optimisation            | Blender                         |
| Scale reference             | 0.3 m measured reference        |
| Initial reconstructed mesh  | 15.6 million triangles          |
| Simplified RealityScan mesh | Approximately 500,000 triangles |
| Web-optimised mesh          | Approximately 250,000 triangles |
| Original texture            | 16K PNG                         |
| Web texture                 | 4K JPEG                         |
| Final format                | GLB                             |
| Final model size            | Approximately 43 MB             |

## Workflow

1. Imported and organised the source photographs in RealityScan.
2. Configured the image-alignment settings and generated an initial sparse reconstruction.
3. Used quality analysis to inspect the reliability and distribution of reconstructed points.
4. Defined the ground plane and corrected the model orientation.
5. Added control points across multiple photographs and applied a 0.3 m reference distance.
6. Set the reconstruction region and generated a normal-detail mesh.
7. Removed surrounding geometry and corrected the base of the model.
8. Simplified the mesh from 15.6 million to approximately 500,000 triangles.
9. Unwrapped the model and selected suitable source images for texture generation.
10. Exported the textured model and prepared a lightweight version in Blender for online presentation.

## Key Decisions and Problem Solving

### Establishing a reliable scale

The first control points were not positioned on the physical scale visible in the photographs, making the resulting measurement unreliable. New points were placed directly on the scale reference and checked across several images before applying the 0.3 m distance.

### Recovering from excessive mesh removal

During mesh cleaning, part of the sculpture’s head was accidentally removed. Instead of repeating the full reconstruction, an earlier component was restored from the RealityScan project history and used to continue the workflow.

### Preparing the model for the web

The original exported model used a 16K texture and was too large for practical online distribution. In Blender, the texture was reduced to 4K and converted to JPEG. The mesh was further simplified to approximately 250,000 triangles, reducing the final GLB to around 43 MB while retaining the principal geometric and surface details.

## Result

The final output is a scaled, cleaned, textured, and web-optimised reconstruction. The project established a reusable workflow for later object, museum, aerial, and outdoor photogrammetry projects.

[Download the optimised GLB model](model/object-reconstruction.glb)

## Limitations

* The original image dataset and RealityScan project are not included.
* The model was created as a training exercise using a provided dataset.
* No independent survey measurements were available for quantitative accuracy assessment.
* The web model is a simplified derivative of the higher-resolution reconstruction.

## Data and Rights

The source photographs were provided exclusively for coursework and are not redistributed. The repository contains only workflow documentation, selected result images, and an optimised reconstruction created during the exercise.
