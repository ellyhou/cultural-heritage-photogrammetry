# Outdoor Photogrammetry of a Pan Sculpture

![Final textured reconstruction](images/cover.jpg)

## Overview

This project documents the independent outdoor capture and photogrammetric reconstruction of a public sculpture representing the Greek god Pan. The complete workflow included acquisition planning, photography, quality assessment, scaling, mesh reconstruction, texture iteration, and web optimisation.

## Project Summary

| Item                        | Details                                |
| --------------------------- | -------------------------------------- |
| Data acquisition            | Independently photographed             |
| Object height               | Approximately 1.6 m                    |
| Photographs                 | Approximately 150                      |
| Capture device              | Smartphone with manual camera settings |
| Reconstruction software     | RealityScan                            |
| Scale reference             | 0.5 m control-point distance           |
| Initial mesh                | Approximately 8.2 million triangles    |
| RealityScan simplified mesh | Approximately 4.1 million triangles    |
| Web-optimised mesh          | Approximately 500,000 faces            |
| Web texture                 | 4K JPEG                                |
| Final model                 | 30.9 MB GLB                            |

## Image Acquisition

![Outdoor capture context](images/capture-context.jpg)

The sculpture was photographed on a cloudy day to reduce harsh shadows. The acquisition strategy used multiple circular paths at different heights, followed by close-up photographs of complex areas.

Maintaining consistent overlap and camera distance was difficult without a turntable. Occluded areas behind the hands, flute, and chest required particular attention.

## Reconstruction

![Reconstruction quality analysis](images/quality-analysis.jpg)

The photographs were aligned and evaluated using point-cloud quality analysis. Lower-quality areas were concentrated around complex features such as the elbows, knees, nose, ears, and horns.

The model was oriented, scaled with control points, cleaned, simplified, unwrapped, and textured. The hollow area between the flute and chest was successfully reconstructed.

## Texture Iteration

![Detailed reconstruction and texture comparison](images/detail-view.jpg)

The first texture contained blurred areas on the back of the sculpture. The model was rebuilt using additional detail images and a larger camera selection for texturing, which improved the result. Some weakness remained around the elbow because of limited lighting and photographic coverage.

| Front view                      | Back view                     |
| ------------------------------- | ----------------------------- |
| ![Front view](images/cover.jpg) | ![Back view](images/back.jpg) |

## Web Optimisation

The exported mesh was reduced to approximately 500,000 faces in MeshLab. The original 16K texture was converted to a 4K JPEG in Blender, producing a 30.9 MB GLB suitable for online presentation.

[Download the optimised GLB model](model/pan-sculpture.glb)

## Key Outcome

This project demonstrated how acquisition planning, lighting, overlap, and targeted detail photographs directly affect reconstruction quality. Iterating on the texture workflow improved the final result and helped identify limitations that could not be solved through processing alone.

## Limitations

* Some occluded areas received limited photographic coverage.
* Texture quality around the elbow remains weaker than the rest of the model.
* The original RealityScan project was not retained.
* The web model is simplified from the full-resolution reconstruction.

## Data and Rights

The source photographs were captured independently for this project. The repository includes selected documentation images and an optimised model rather than the complete photograph set.
