# Single-String Completion Packer (3D OpenSCAD)

Parametric 3D CAD generator for a **downhole single-string completion packer** written in Python using **SolidPython** and **OpenSCAD**.

![Single Packer 3D Model](./image.png)

## Features

- Fully parametric `CONFIG` dictionary controlling tubing OD/ID, outer housing, inner sleeve/core radii, and rounded slot cutouts.
- Modular geometry builders (`create_slot_hull`, housing, elastomer/sealing elements) that compile directly to `.scad` for 3D rendering or STL export in OpenSCAD.

## Usage

```bash
pip install solidpython
python "single packer.py"
```

Open the generated `.scad` file in [OpenSCAD](https://openscad.org/) to inspect or export to STL.

---

## Author & License

**Omar Yilmaz** — Department of Petroleum Engineering, University of Kirkuk ([GitHub](https://github.com/Omar-Yilmaz))  
Licensed under the [MIT License](./LICENSE).
