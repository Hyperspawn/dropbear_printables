<p align="center"><img src="v2/sheet_printed.jpg" alt="The printed parts that changed in Dropbear v2" width="100%"></p>

# dropbear_printables

Every 3D-printed part of Dropbear, as STL and print plates, with print settings.

[Dropbear](https://github.com/Hyperspawn/Dropbear) › [Hardware](https://github.com/Hyperspawn/dropbear_hardware) › **dropbear_printables**

[![code: PolyForm Noncommercial](https://img.shields.io/badge/code-PolyForm%20Noncommercial%201.0-1f6feb)](LICENSE) [![assets: CC BY-NC-SA 4.0](https://img.shields.io/badge/assets-CC%20BY--NC--SA%204.0-8250df)](LICENSE-ASSETS)
 ![Dropbear v2](https://img.shields.io/badge/Dropbear-v2-0d1117)

Every 3D-printed part of the Dropbear humanoid: print plates (`.3mf`) and STLs per subassembly. **v2** (November
2026, the final actuators) changed 56 printed parts, moved 8 parts to machined 7075 aluminium and re-machines 16
aluminium parts. Those come first below; every other part is printed as in v1.

## v2: the parts that changed

<p align="center"><img src="v2/sheet_printed.jpg" width="100%" alt="The 56 printed parts that changed in v2, as they lie on the bed"></p>

| Folder | What | How to make it |
|---|---|---|
| [`v2/printed/<subassembly>/`](v2/printed) | 56 printed parts, both sides: new motor mount rings, hub pads, clearance cuts, the ankle-B standoff, locating-pin holes (about 2.1 kg of PLA) | print **solid** (100 % infill or 6+ walls). Each STL is already turned the way it was checked: the motor's mounting face parallel to the bed ("printed flat") |
| [`v2/machined_7075/<subassembly>/`](v2/machined_7075) | 8 parts that were printed in v1: the four ankle cranks and the four hip hubs (hip roll, hip pitch) | machine in **7075-T6** aluminium, same shape; the STL is the reference |
| [`v2/remachine_aluminium/<subassembly>/`](v2/remachine_aluminium) | 16 existing aluminium parts | add the new bolt circles and reliefs; the STL is the finished shape |

Every part, with what changed, its volume in v1 and v2, how it lies on the bed and its strength margin:
**[v2/CHANGED_IN_v2.md](v2/CHANGED_IN_v2.md)** (and `v2/parts.json`).

- **Why these parts changed:** each new motor sits in a mount ring with its real bolt circle, and everything that moved
  or cleared for it was re-made. The method, the finite-element results and the moving-parts check are in
  [dropbear_cad](https://github.com/Hyperspawn/dropbear_cad); the motors and why are in
  [Dropbear versions/v2](https://github.com/Hyperspawn/Dropbear/blob/main/versions/v2/README.md).
- **Strength:** every changed printed part in a motor's load path has at least 3.6x margin printed flat, in the
  hardest load from 17 recorded motions (solid PLA; PETG, PA-CF or CF-PETG do better). Each part's margin is in
  CHANGED_IN_v2.md. Parts that only cleared room for a motor carry no new load.
- **Material for v2 load-path parts:** solid PLA was the analysis' baseline; PETG / PA-CF are fine. Do not print the
  7075 parts: they bend far past any printable plastic.
- **Nothing in v2 has been printed and fitted yet.** Check one of each motor against its bolt circle and pin holes on
  the bench before printing a full set.

<details><summary>The 7075 and re-machined aluminium parts</summary>

<img src="v2/sheet_machined_7075.jpg" width="100%" alt="The parts now machined in 7075">
<img src="v2/sheet_remachine_aluminium.jpg" width="100%" alt="The aluminium parts to re-machine">

</details>

## v1 (2025): every printed part

<img width="300" height="300" alt="Right Leg 3D Printable" src="https://github.com/user-attachments/assets/cc5796e8-4c5e-4b9e-813f-81fa9d825714" />
<img width="300" height="300" alt="Right Arm 3D Printable" src="https://github.com/user-attachments/assets/0aaef4f2-cf4a-44a9-bb9d-e8f28149bf2c" />
<img width="300" height="300" alt="Pelvis 3D Printable" src="https://github.com/user-attachments/assets/21583474-02d9-4a7d-b3f3-aa0b01e1f755" />
<img width="300" height="300" alt="Head 3D Printable" src="https://github.com/user-attachments/assets/131213f5-afcb-4bce-aa4b-1fb347a74cc5" />
<img width="300" height="300" alt="Left Leg 3D Printable" src="https://github.com/user-attachments/assets/1f07dd51-e995-430e-b845-2d66654f2edf" />
<img width="300" height="300" alt="Left Arm 3D Printable" src="https://github.com/user-attachments/assets/cd8b818c-7adb-4a46-9404-cbe0aa7767bd" />

### Repository structure (v1)

```
dropbear_printables/
│   ├── head/
│       └── plates/
│       └── STLs/
│   ├── torso/
│   ├── left_arm/
│   ├── right_arm/
│   ├── left_leg/
│   ├── right_leg/
│   └── pelvis/
├── print_settings.md/
└── README.md
```

### Getting started (v1)

```bash
git clone https://github.com/Hyperspawn/dropbear_printables.git
```

Open `.3mf` files in PrusaSlicer, Bambu Studio, or Cura for a pre-arranged plate of parts.

<img width="495" height="329" alt="image" src="https://github.com/user-attachments/assets/a4ef31f3-188d-4fd1-8e9d-c6adaf9b0399" />


### Print settings (v1)

| Setting         | Value                     |
|----------------|---------------------------|
| Layer Height    | 0.2 mm                    |
| Infill          | 40–60%                    |
| Supports        | Where indicated           |
| Walls/Perimeters| 3                         |
| Material        | PETG / ABS (preferred)    |

- Use **PLA** only for prototypes.
- **TPU** may be needed for specific damping/flexible parts.



### Subassemblies (v1)

Each subassembly folder includes:
- `.3mf` print plate file
- Individual `.stl` part files




### Visuals (v1)

All rendered and exploded views are in the `renders/` directory to help during assembly. You may reference these when printing or aligning orientation.



### Tips (v1)

- Double-check orientations for parts with overhangs.
- For strength-critical parts (like leg brackets), prefer **CF-PETG** or **Nylon**.
- Mirror right-arm or right-leg parts as needed unless a separate folder exists.

## How it fits

Part of **Hardware** (CAD, printed parts, BOM, electronics and firmware). Hub: [dropbear_hardware](https://github.com/Hyperspawn/dropbear_hardware). Neighbours: [dropbear_hardware](https://github.com/Hyperspawn/dropbear_hardware), [dropbear_cad](https://github.com/Hyperspawn/dropbear_cad), [dropbear_carapace](https://github.com/Hyperspawn/dropbear_carapace), [dropbear_bom](https://github.com/Hyperspawn/dropbear_bom), [dropbear_electronics](https://github.com/Hyperspawn/dropbear_electronics), [dropbear_firmware](https://github.com/Hyperspawn/dropbear_firmware), [Dropbear-Neck-Assembly](https://github.com/Hyperspawn/Dropbear-Neck-Assembly), [dropbear-feet](https://github.com/Hyperspawn/dropbear-feet).
The whole ecosystem: [Dropbear](https://github.com/Hyperspawn/Dropbear) (start there) · docs: [dropbear_docs](https://github.com/Hyperspawn/dropbear_docs).

## Credits

Parts designed by Hyperspawn in Dropbear's CAD. v2 parts generated by dropbear_cad from the final CAD.

## Licence

Code: [PolyForm Noncommercial 1.0.0](LICENSE). Everything else (CAD, models, docs, images, video, data, weights): [CC BY-NC-SA 4.0](LICENSE-ASSETS). Noncommercial use, sharing and remixing are welcome; commercial use needs a license from [Hyperspawn](https://hyperspawn.co) (priyanshu@hyperspawn.co). Files published here before 2026-11-30 keep the MIT licence they were published under (LICENSE-2025). "Dropbear" and "Hyperspawn" are trademarks: see [TRADEMARKS.md](TRADEMARKS.md).
