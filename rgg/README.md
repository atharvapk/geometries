# RGG — Random Geometry Generator

Generate random 3D primitives (Box, Sphere, Cylinder) using OpenCASCADE and export them as STEP files.

## Setup

```bash
# Install via conda (recommended for macOS ARM64)
conda create -n geometries python=3.9 -y
conda install -n geometries -c conda-forge pythonocc-core -y
conda activate geometries

# Optional: Qt backend for the macOS 3D viewer
python -m pip install PyQt5==5.15.11

# Or via pip on supported platforms (from repo root)
pip install -r rgg/requirements.txt

# Or from inside rgg/
pip install -r requirements.txt
```

## Usage

From the repository root:

```bash
# Generate a random shape
python rgg/experiments/rgg_run.py

# Force a specific shape
python rgg/experiments/rgg_run.py --shape Box
python rgg/experiments/rgg_run.py --shape Sphere
python rgg/experiments/rgg_run.py --shape Cylinder

# Launch 3D viewer after export
python rgg/experiments/rgg_run.py --viewer
python rgg/experiments/rgg_run.py --shape Cylinder --viewer

# Custom output directory
python rgg/experiments/rgg_run.py --output-dir my_output/
```

You can also run from inside `rgg/` with `python experiments/rgg_run.py`.

## Output

- One STEP file per run saved to `rgg/RGGoutputs/` by default (regardless of working directory)
- Files named: `rgg_<shape>_<YYYYMMDD>_<HHMMSS>.step`
- All shapes centered at origin, fitting within 30×30×30 mm bounding box
- Export format: STEP AP242
