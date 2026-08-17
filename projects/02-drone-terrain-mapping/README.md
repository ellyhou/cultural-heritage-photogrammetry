# Drone-Based Archaeological Terrain Mapping

![Textured archaeological terrain reconstruction](images/cover.jpeg)

## Overview

This case study documents a drone-photogrammetry workflow for reconstructing and mapping an archaeological landscape from a provided aerial image dataset.

The project focused on georeferencing with Ground Control Points (GCPs), camera calibration, terrain reconstruction, mesh optimisation, ground classification, and the production of an orthophoto, Digital Surface Model (DSM), and Digital Terrain Model (DTM).

The source aerial images and control-point data were provided as course material and are not redistributed in this repository.

## Project Summary

| Item                        | Details                                      |
| --------------------------- | -------------------------------------------- |
| Data source                 | Provided drone-image dataset                 |
| Reconstruction software     | RealityScan                                  |
| Model inspection            | MeshLab                                      |
| Coordinate reference system | EPSG:32633                                   |
| Camera distortion model     | Brown4 with Tangential 2                     |
| Georeferencing method       | Ground Control Points                        |
| Initial mesh                | Approximately 33 million triangles           |
| Simplified mesh             | Approximately 15 million triangles           |
| Derived outputs             | Orthophoto, DSM and DTM                      |
| Export formats              | OBJ, TIFF and DXF-compatible spatial outputs |

## Workflow

1. Imported the drone photographs and grouped camera calibration using EXIF information.
2. Set the project coordinate reference system to EPSG:32633.
3. Applied the Brown4 with Tangential 2 distortion model to reduce the risk of bowl-shaped terrain deformation.
4. Imported the supplied Ground Control Points and manually verified their positions across the source photographs.
5. Changed the camera prior pose to unknown and realigned the photographs to improve the GCP solution.
6. Defined the reconstruction region and generated a normal-detail terrain mesh.
7. Removed disconnected and unnecessary geometry from the reconstructed scene.
8. Simplified the mesh from approximately 33 million to 15 million triangles.
9. Generated UV coordinates and textured the terrain model.
10. Classified the mesh as ground terrain.
11. Produced and exported an orthophoto, DSM and DTM.
12. Inspected the exported reconstruction in MeshLab.

## Georeferencing

![Ground Control Point configuration](images/gcp-georeferencing.jpeg)

Ground Control Points were imported from the provided survey file and manually matched to visible markers in the aerial photographs. Camera prior positions were set to unknown before realignment so that the reconstruction could be adjusted according to the control-point information rather than relying exclusively on the original image metadata.

## Reconstructed Terrain

![Overview of the textured terrain model](images/terrain-model-overview-1.jpeg)

![Alternative view of the reconstructed terrain](images/terrain-model-overview-2.jpeg)

The reconstruction preserves the overall archaeological landscape together with visible walls, steps, surface variation, scattered architectural elements, and surrounding terrain. Mesh inspection also revealed weaker geometry and texture around vegetation and along the outer edges of the photographed area.

## Orthophoto

![Generated orthophoto](images/orthophoto.jpeg)

The georeferenced reconstruction was used to generate an orthographic image suitable for spatial documentation and further use in GIS-based analysis.

## DSM and DTM

![Comparison between the Digital Surface Model and Digital Terrain Model](images/dsm-dtm-comparison.jpeg)

The Digital Surface Model represents the reconstructed upper surface, including above-ground features, while the Digital Terrain Model represents the classified ground surface. Producing both outputs demonstrates how photogrammetric reconstruction can support archaeological mapping beyond visual 3D presentation.

## Key Technical Decisions

### Camera distortion correction

The Brown4 with Tangential 2 model was selected to reduce systematic lens distortion that could otherwise produce a curved or bowl-shaped terrain surface.

### GCP-based realignment

The first alignment retained camera-position assumptions from the source metadata. Setting the absolute prior pose to unknown and realigning allowed the control points to exert greater influence on the spatial solution.

### Ground classification

The reconstructed mesh was classified to distinguish ground terrain from other reconstructed surface elements. This classification provided the basis for generating separate DSM and DTM products.

### Mesh simplification

The mesh was reduced from approximately 33 million to 15 million triangles. This improved handling and export performance while retaining the major archaeological and topographic features.

## Result

The project produced a georeferenced textured terrain reconstruction together with an orthophoto, DSM and DTM. It demonstrates a complete workflow connecting drone imagery, photogrammetric reconstruction, survey control, terrain classification, and GIS-compatible outputs.

## Limitations

* The aerial imagery and GCP dataset were provided for coursework.
* Quantitative GCP or checkpoint error values were not preserved in the final documentation.
* Vegetation and incomplete photographic coverage introduced local texture and geometry artefacts.
* The exported OBJ is approximately 1.75 GB and is not suitable for direct browser-based delivery.
* The full-resolution model and original spatial datasets are therefore not included in this repository.

## Data and Model Availability

The original aerial photographs, Ground Control Point file, RealityScan project, full-resolution OBJ, and TIFF outputs are not redistributed. This repository presents selected visual results and workflow documentation for portfolio purposes.
