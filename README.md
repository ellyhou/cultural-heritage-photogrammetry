# Cultural Heritage Photogrammetry

![Outdoor photogrammetry reconstruction of a Pan sculpture](projects/05-outdoor-pan-sculpture/images/cover.jpg)

A collection of five photogrammetry case studies exploring object reconstruction, drone mapping, controlled indoor capture, archaeological-site documentation, and outdoor field acquisition.

The projects trace a progression from guided reconstruction with provided datasets to independently planned photography and complete capture-to-model workflows.

## Project Overview

| Project                                                                  | Data acquisition        | Focus                                                 | Deliverable          |
| ------------------------------------------------------------------------ | ----------------------- | ----------------------------------------------------- | -------------------- |
| [01 · Object Reconstruction](projects/01-object-reconstruction/)         | Provided dataset        | Scaling, quality analysis and mesh cleanup            | 43 MB GLB            |
| [02 · Drone Terrain Mapping](projects/02-drone-terrain-mapping/)         | Provided aerial dataset | GCPs, georeferencing, orthophoto, DSM and DTM         | Visual documentation |
| [03 · Museum Object](projects/03-museum-object/)                         | Independently captured  | Lightbox, turntable and controlled indoor photography | 20.7 MB GLB          |
| [04 · Temple Site Documentation](projects/04-temple-site-documentation/) | Provided dataset        | Reconstruction troubleshooting and cross-sections     | 33.4 MB GLB          |
| [05 · Outdoor Pan Sculpture](projects/05-outdoor-pan-sculpture/)         | Independently captured  | Field acquisition, occlusion and texture iteration    | 30.9 MB GLB          |

## Case Studies

### 01 · Object Reconstruction

[![Object reconstruction](projects/01-object-reconstruction/images/cover.jpg)](projects/01-object-reconstruction/)

A foundational object-photogrammetry workflow covering image alignment, point-cloud assessment, control-point scaling, mesh cleanup, texture generation, and web optimisation.

The original mesh was reduced from 15.6 million triangles to an approximately 250,000-triangle web model.

### 02 · Drone Terrain Mapping

[![Drone terrain reconstruction](projects/02-drone-terrain-mapping/images/cover.jpeg)](projects/02-drone-terrain-mapping/)

A drone-photogrammetry workflow using Ground Control Points and EPSG:32633 georeferencing. The project produced a textured archaeological terrain reconstruction, orthophoto, Digital Surface Model, and Digital Terrain Model.

### 03 · Museum Object Photogrammetry

[![Indoor object reconstruction](projects/03-museum-object/images/cover.jpg)](projects/03-museum-object/)

An independently captured small-object reconstruction using a lightbox, rotating turntable, manual focus, four camera-height levels, and targeted detail photography.

The final web model contains approximately 400,000 faces and a 4K texture.

### 04 · Temple Site Documentation

[![Temple site reconstruction](projects/04-temple-site-documentation/images/cover.jpg)](projects/04-temple-site-documentation/)

An archaeological-site reconstruction focused on bounding-box correction, mesh rebuilding, cleanup, and the generation of vertical and horizontal cross-sections for CAD or GIS use.

### 05 · Outdoor Pan Sculpture

[![Outdoor sculpture reconstruction](projects/05-outdoor-pan-sculpture/images/cover.jpg)](projects/05-outdoor-pan-sculpture/)

An independently planned outdoor photogrammetry project based on approximately 150 smartphone photographs. The workflow addressed changing capture distance, complex occlusion, point-cloud quality, control-point scaling, and iterative texture reconstruction.

## General Workflow

```text
Capture planning or dataset assessment
              ↓
Image review and camera alignment
              ↓
Point-cloud quality analysis
              ↓
Scaling or georeferencing
              ↓
Reconstruction-region definition
              ↓
Mesh generation and cleanup
              ↓
Mesh simplification
              ↓
UV unwrapping and texturing
              ↓
Web optimisation and GLB export
```

## Tools and Methods

* RealityScan for alignment, reconstruction, scaling, georeferencing, meshing, and texturing
* MeshLab for model inspection and texture-aware mesh simplification
* Blender for material preparation, texture optimisation, GLB export, and presentation images
* Ground Control Points and coordinate-reference systems
* Orthophoto, DSM, DTM, and cross-section generation
* Controlled indoor and outdoor photographic acquisition

## Repository Structure

```text
cultural-heritage-photogrammetry/
├── README.md
└── projects/
    ├── 01-object-reconstruction/
    │   ├── README.md
    │   ├── images/
    │   └── model/
    ├── 02-drone-terrain-mapping/
    │   ├── README.md
    │   └── images/
    ├── 03-museum-object/
    │   ├── README.md
    │   ├── images/
    │   └── model/
    ├── 04-temple-site-documentation/
    │   ├── README.md
    │   ├── images/
    │   └── model/
    └── 05-outdoor-pan-sculpture/
        ├── README.md
        ├── images/
        └── model/
```

## Model Optimisation

The original photogrammetric exports ranged from hundreds of megabytes to more than one gigabyte. Selected models were prepared for portfolio use by:

* reducing mesh density with texture-aware decimation;
* converting 16K PNG textures to 4K JPEG;
* checking UV and material consistency;
* packaging geometry and textures as single GLB files.

The optimised models are intended for convenient viewing and are not replacements for the original high-resolution reconstructions.

## Data Availability and Rights

Projects 01, 02, and 04 were created from image datasets provided for coursework. Those source images and associated survey files are not redistributed.

Projects 03 and 05 use independently captured photographs. The complete source photograph sets and original RealityScan projects are not included.

Unless explicitly stated otherwise, the materials in this repository are presented for portfolio and educational documentation. No general permission for reuse or redistribution is granted.
