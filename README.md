# ASCII Protein Viewer

A web application for viewing protein structures rendered as ASCII art using shape-based character matching with GPU-accelerated shader passes.

Upload any protein structure file, and the viewer converts the 3D molecular rendering into real-time, interactive ASCII art that you can rotate, zoom, and pan — directly in your browser.

## How It Works

This project combines two domains:

1. **Protein structure rendering** — parsing molecular formats (PDB, mmCIF, BinaryCIF, SDF, MOL2, XYZ) and rendering them as 3D geometry with WebGL
2. **Shape-based ASCII conversion** — a multi-pass GPU shader pipeline that converts the rendered image into ASCII characters by matching spatial brightness patterns, not just overall density

### The ASCII Technique

Traditional ASCII art maps each pixel region to a single brightness value, then picks a character from a density ramp (`. : - = + * # % @`). This produces blobby, low-fidelity results.

The shape-based approach (from [Alex Harri's deep dive](https://alexharri.com/blog/ascii-rendering), with an open-source reference implementation at [mayz/ascii-renderer](https://github.com/mayz/ascii-renderer)) works differently:

1. Divide the rendered image into a grid of cells sized to monospace character aspect ratios
2. Sample each cell with 6 circular regions arranged in a 2x3 grid, producing a **6-dimensional vector** describing the spatial distribution of brightness
3. Pre-compute the same 6D vector for every printable ASCII character
4. Find the character whose shape vector is closest (by Euclidean distance) to each cell's vector
5. Enhance with directional contrast using neighboring cells for sharper edges

A diagonal edge gets matched to `/` or `\`. A horizontal line gets `—`. This preserves structural detail that density-based methods discard entirely.

### GPU Pipeline

The entire ASCII conversion runs as **sequential WebGL2 shader passes** on the GPU:

1. Render the protein scene to an offscreen framebuffer
2. Internal sampling pass — collect 6D brightness vectors per cell
3. External sampling pass — sample neighboring cells for contrast
4. Global contrast enhancement pass
5. Directional contrast enhancement pass
6. Character lookup + final output pass

This enables real-time performance with interactive rotation and zooming.

## Features

### Rendering Modes

- **Surface** — solvent-accessible or molecular surface representation. Shows the overall shape and topology of the protein. Produces the strongest ASCII results due to solid filled volumes with clear shading gradients.
- **Cartoon** — secondary structure visualization with helices as coiled ribbons, beta-sheets as flat arrows, and loops as thin tubes. The iconic protein representation.

### Color Palettes

All palettes are applied per-character, with each ASCII character colored based on the source pixel region:

| Palette | Description |
|---------|-------------|
| **Monochrome** | Single user-selectable color on a dark background (classic terminal aesthetic) |
| **PyMOL Default** | Carbon gray, oxygen red, nitrogen blue, sulfur yellow — the standard CPK-adjacent scheme |
| **PyMOL Cyan** | Light cyan carbons with standard heteroatom colors |
| **PyMOL Forest** | Green carbons, commonly used for ligand highlighting |
| **PyMOL Sunset** | Warm orange carbons with complementary heteroatom colors |
| **Chain Rainbow** | Each chain assigned a distinct color from a rainbow gradient |
| **B-factor Heatmap** | Blue (low) to red (high) temperature factor coloring |
| **Secondary Structure** | Helices, sheets, and loops each in a distinct color |

### Input

- **File upload** — drag-and-drop or file picker supporting PDB, mmCIF/PDBx, BinaryCIF, SDF, MOL2, and XYZ formats
- **PDB ID lookup** — enter a 4-character PDB ID to fetch directly from RCSB

## Tech Stack

- **Rendering**: WebGL2 with custom shader pipeline
- **Protein parsing**: [Mol*](https://github.com/molstar/molstar) parsers (PDB, mmCIF, BinaryCIF) + [3Dmol.js](https://github.com/3dmol/3Dmol.js) for additional format support
- **Protein geometry**: 3Dmol.js for surface/cartoon mesh generation, or Mol* for geometry computation
- **ASCII conversion**: Custom GLSL shader passes implementing shape-based 6D vector matching
- **Frontend**: TypeScript, HTML Canvas for final ASCII output
- **Inspired by**: [Alex Harri's ASCII rendering deep dive](https://alexharri.com/blog/ascii-rendering) and [mayz/ascii-renderer](https://github.com/mayz/ascii-renderer)

## Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build
```

## License

MIT
