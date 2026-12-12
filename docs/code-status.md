# Implementation Interfaces and Geometric Scale

## CG-Floor: training, generation, and three-dimensional conversion

[CG-Floor](https://github.com/franklhj/CG-Floor) exposes interfaces for [VQ-VAE training](https://raw.githubusercontent.com/franklhj/CG-Floor/main/cgfloor/train_vqvae.py), [floorplan generation](https://raw.githubusercontent.com/franklhj/CG-Floor/main/scripts/test_generate.py), and [three-dimensional conversion](https://raw.githubusercontent.com/franklhj/CG-Floor/main/scripts/to3d/to3d.py).

For reference samples, the conversion reads `dmax` from `info.json` and divides it by 512 to obtain scale. Generated samples accept an explicit `--scale`, or use a prediction based on total graph nodes and counts of nine room classes. The [scale and loading code](https://raw.githubusercontent.com/franklhj/CG-Floor/main/scripts/to3d/to3d.py#L721-L753) defines these paths.

Reference, predicted, and user-specified scales provide three geometric conditions for comparison. The same plan can be evaluated for edge-length error, area error, clear door width, and subsequent simulation outcomes. A 10% increase in linear scale produces a 21% increase in area, supplying a direct sensitivity test.

## FloorDiffusion: domain adaptation and image inpainting

[FloorDiffusion](https://github.com/JongHwa-Shim/FloorDiffusion) connects low-rank adaptation, preprocessing, and baseline implementations with local floorplan inpainting. The [interaction guide](interaction-and-shape.md) describes comparisons linking pixel conditions to extracted geometry.

## TLC-PLAN and precedent retrieval

[TLC-PLAN](https://github.com/w695874/TLC-PLAN) provides a vector-generation implementation. [AIBIM_House-Finder](https://github.com/andWHISKEY/AIBIM_House-Finder) supplies a precedent-retrieval interface. Their distinct outputs support separate measurements for retrieval, adaptation, and new generation. The [resource directory](software.md) groups additional author entries.
