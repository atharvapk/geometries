# Geometries

Geometric modelling, CAD conversion, and open-source geometry kernel experiments for CAE.

## Projects

- [`rgg/`](./rgg/README.md) — Generates random 3D STEP primitives with OpenCASCADE.
- [`sdfKernel/`](./sdfKernel/README.md) — Signed Distance Field (SDF) geometry kernel experiments.
- [`cad-conversion/`](./cad-conversion/README.md) — Automated CAD-to-STEP conversion scripts and tooling.

## Research Questions

1. How do we know there's something there? UV-net's trimming mask? Can we improve on that?
2. We can do planes and Signed Distance Field (SDF) enclosing, but what if we want to translate?
3. Can we encode multiple into one form? Carrying the SDF and the B-Rep? So that we can bypass user conversion for CAE prototyping.
