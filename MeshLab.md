# MeshLab

  - **Status**: Stable and maintained; releases available in recent years.
  - **Last checked**: 2025-11-18
  - **Evidence**: [Website](https://www.meshlab.net/), [GitHub](https://github.com/cnr-isti-vclab/meshlab)

## Overview
Open-source system for processing and editing 3D triangular meshes. Common operations include cleaning, repair, simplification/decimation, remeshing, alignment, measurement, color/texture processing, and format conversion.

## Typical use-cases
- Clean and repair neuron surface meshes (remove artifacts, fix non-manifold edges)
- Simplify/decimate meshes for downstream visualization or simulation
- Convert between mesh formats for pipelines

## Data types / Formats
- PLY, OBJ, STL, OFF, 3DS, glTF, and others

## Platforms / Interfaces
- OS: Windows, macOS, Linux
- Interfaces: GUI, CLI (meshlabserver)

## License
- GPL-3.0-or-later

## Language / Dependencies
- C++/Qt; based on VCG library

## Links
- Website: https://www.meshlab.net/
- Docs: https://www.meshlab.net/#documentation
- Source: https://github.com/cnr-isti-vclab/meshlab

## Tutorials / Examples
- https://www.meshlab.net/#documentation

## Related / Alternatives
- [[f3d]] — lightweight 3D viewer/raytracer
- [[CGAL]] — geometry algorithms library used in custom pipelines

## Notes / Limitations
- Focused on surface meshes; limited volumetric mesh tooling
- GUI-centric workflows; batch via meshlabserver for automation

## Tags
- geometry, mesh, editing, visualization