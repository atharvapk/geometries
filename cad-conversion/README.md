# CAD Conversion

Scripts and notes for self-sufficient CAD conversion tooling.

## Scripts

- `sldwrks2step.cs` — Prototype SolidWorks COM automation script (currently Python `win32com.client` code despite the `.cs` extension) that opens a `.sldprt` file silently and exports it to STEP AP242 via `OpenDoc6` and `SaveAs3`.

## Objectives for Self-Sufficient CAD Conversion Tools

1. Run the FreeCAD SolidWorks plugin (sw2fc) via CLI to extract raw Parasolid B-Rep geometry directly from .sldprt files on Linux.
2. Use OpenSW (WebAssembly) to unpack uncompressed Parasolid .x_t streams from .sldprt files without installing CAD software.
3. Write a headless C#/Python COM worker on Windows to batch export .sldprt files to STEP AP242 using silent OpenDoc6 and SaveAs3 calls.
4. Execute Creo Distributed Batch (ptcdbatch.bat) from the command line to automate bulk export of .prt files to STEP AP242.
5. Deploy a lightweight FastAPI service on Windows to accept remote conversion jobs and dispatch them to your local SolidWorks/Creo seats.
6. Ingest exported STEP files into Open CASCADE (pythonocc-core) to traverse topological faces, edges, and feature boundaries.
7. Run FreeCAD's headless Python Part module on Linux to compute volumes, bounding boxes, and surface areas directly from STEP files.
