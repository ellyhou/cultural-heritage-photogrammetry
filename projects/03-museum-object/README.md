# Museum Object Photogrammetry

![Final textured reconstruction](images/cover.jpg)

## Overview

This case study documents the independent image acquisition and photogrammetric reconstruction of a small sculptural object in a controlled indoor setting.

Unlike the earlier exercises based on provided image datasets, this project included the complete capture workflow: lighting design, turntable configuration, camera positioning, focus control, coverage planning, image review, reconstruction, scaling, mesh cleanup, texturing, and web optimisation.

## Project Summary

| Item                          | Details                                      |
| ----------------------------- | -------------------------------------------- |
| Data acquisition              | Independently photographed                   |
| Object size                   | Approximately 20 × 10 × 10 cm                |
| Capture environment           | Indoor lightbox and rotating turntable       |
| Camera strategy               | Four complete rotations at different heights |
| Images per automated rotation | 19                                           |
| Focus                         | Manual                                       |
| Colour reference              | Neutral grey card                            |
| Scale reference               | 0.1 m control-point distance                 |
| Reconstruction software       | RealityScan                                  |
| Mesh optimisation             | MeshLab                                      |
| Web preparation               | Blender                                      |
| Optimised mesh                | Approximately 400,000 faces                  |
| Texture                       | 4K JPEG                                      |
| Final format                  | GLB                                          |
| Final model size              | Approximately 20.7 MB                        |

## Image Acquisition

![Indoor photogrammetry capture setup](images/capture-setup.jpg)

The object was photographed inside a lightbox using a camera, tripod, and automated rotating turntable. The sculpture contains fine carved details in the hair and a recessed area between the chin, neck, and base, making lighting and viewpoint coverage particularly important.

For each rotation, the controller was configured for 19 photographs across 360 degrees, allowing the first and final images to overlap. Four complete rotations were captured at different camera heights. Additional close-up photographs were taken where the standard rotations did not sufficiently record recessed or finely carved areas.

A neutral grey card was photographed before the main sequence to support colour correction. Autofocus was disabled, and manual focus was used to maintain consistent sharpness throughout each rotation.

## Reconstruction Workflow

1. Reviewed the captured photographs and removed images containing hands, labels, or the colour reference card.
2. Imported the selected images into RealityScan and configured the alignment settings.
3. Generated an initial sparse reconstruction and evaluated its completeness.
4. Identified missing coverage around the top of the head and lower part of the sculpture.
5. Repeated alignment with revised settings and inspected the resulting point cloud.
6. Set the ground plane and oriented the sculpture.
7. Added two control points across multiple photographs and applied a 0.1 m reference distance.
8. Defined the reconstruction region and generated the mesh.
9. Removed unwanted surrounding geometry and closed non-essential holes.
10. Corrected image colour, generated UV coordinates, and textured the model.
11. Simplified the exported mesh in MeshLab.
12. Reduced the original 16K texture to a web-appropriate 4K texture and exported the final GLB from Blender.

## Final Model

| Front three-quarter view                           | Alternative view                                         |
| -------------------------------------------------- | -------------------------------------------------------- |
| ![Front view of the final model](images/cover.jpg) | ![Alternative view of the final model](images/view2.jpg) |

The final reconstruction preserves the overall form of the sculpture together with the facial features, hair carving, recessed neck geometry, and surface texture.

[Download the optimised GLB model](model/museum-object.glb)

## Key Decisions and Problem Solving

### Controlled rotational coverage

Using four camera-height levels provided consistent horizontal coverage while reducing gaps between the upper and lower parts of the object. Additional close-up images were necessary for areas that remained difficult to observe during automated rotation.

### Manual focus and stable camera placement

Manual focus prevented the camera from changing focus between successive views. The tripod height was adjusted carefully while keeping the base stable, reducing unwanted changes in camera position.

### Responding to incomplete reconstruction

The initial point cloud did not fully reconstruct the top of the head or the lower part of the sculpture. This demonstrated that a regular turntable sequence alone does not guarantee complete coverage, especially for surfaces visible only from steep upper or lower angles.

### Web optimisation

The original OBJ was approximately 980.9 MB and unsuitable for online distribution. The mesh was reduced to approximately 400,000 faces in MeshLab, while the original 16K texture was converted to a 4K JPEG. The resulting GLB is approximately 20.7 MB and retains the principal visual details of the reconstruction.

## Result

This project demonstrates an end-to-end indoor photogrammetry workflow, from independent capture planning to a lightweight web-ready model. It also highlights the relationship between acquisition decisions and reconstruction quality: missing geometry cannot always be corrected during processing if the necessary viewpoints were not photographed.

## Limitations

* The first automated image sequence did not fully cover the top and lower surfaces.
* Recessed areas required additional targeted photographs.
* The original RealityScan project was not retained.
* The web model is simplified from the full-resolution reconstruction.
* The complete source photograph set is not included in the repository.

## Data and Rights

The photographs used for this reconstruction were captured independently for the project. This repository contains selected documentation images and an optimised model rather than the complete source image set.
