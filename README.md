# Projet 3D — Conceptual 3D preview report

This project generates a browser-based Three.js visualization and a checklist/report from a short project description.

## Current capabilities

- Detects a few keywords (phone stand, camera mount, electronics enclosure, gear).
- Selects illustrative material and slicer settings.
- Generates a rotatable conceptual Three.js preview in `report.html`.
- Provides a basic fabrication checklist.

## Important limitations

- It does **not** generate a CAD model, STL, STEP, or G-code file.
- Geometry and print settings are illustrative and not engineering-validated.
- Do not use the output as a certified manufacturing plan or for safety-critical parts.
- Validate dimensions, tolerances, loads, material compatibility, and slicer settings in proper CAD/slicer software before printing.

## Run

```bash
python generate_report.py "Support téléphone"
```

Or run the GitHub Actions workflow manually and provide a project idea.

## Monetization path

The realistic offer is a paid **concept visualization and print-preparation brief**, not a finished printable model. The customer must approve dimensions and use a qualified designer/engineer for functional or safety-critical parts. No checkout or sales are configured.
