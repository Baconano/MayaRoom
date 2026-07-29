# Maya 3D Isometric Room - Beginner Tutorial

An introduction to 3D modeling, texturing, and rendering in Autodesk Maya by constructing a detailed isometric room scene from scratch.

![Maya Room Preview](maya.png)

## Original Tutorial
* **Source Video:** [I Can Teach You Maya in 20 MINUTES! | Beginner Tutorial](https://youtu.be/SM1UHuV_YsE?si=mpB625NnbQo0c1np)
* **Creator:** Game Dev Academy (Shane)

---

## Essential Maya Controls

### Camera Navigation
> **Note:** A 3-button mouse is required.
* **Tumble (Rotate):** `Alt` + `Left Mouse Button`
* **Track (Pan):** `Alt` + `Middle Mouse Button`
* **Dolly (Zoom):** `Alt` + `Right Mouse Button`

### Hotkeys & Shortcuts
| Key Combo | Action |
| --- | --- |
| `Ctrl + D` | Duplicate mesh |
| `Shift + D` | Duplicate Special (repeats transformation/offset) |
| `Ctrl + E` | Extrude selected faces/edges |
| `Ctrl + B` | Bevel selected edges |
| `J` (Hold) | Snap rotation (15° increments) |
| `7` | Enable Scene Lighting in Viewport |

---

## Step-by-Step Workflow

### 1. Base & Flooring
* **Base Platform:** Created a core cube mesh, adjusted dimensions to `24 x 1 x 24` via the Channel Box.
* **Floorboards:** Built a single wooden plank, applied an edge bevel (`Segments: 2`), duplicated across the base using `Ctrl + D` and `Shift + D` (Duplicate Special).

### 2. Walls & Window Frame
* **Walls:** Extruded top faces of a corner cube with **Keep Faces Together** set to `Off`. Added edge loops using the **Multi-cut Tool** (`Ctrl + Click`) and beveled running edges.
* **Window Cutout:** Extruded interior and exterior wall faces, scaled down, and deleted to make an opening.
* **Frame & Panes:** Created a hollow, thick inner frame using face extrusions (`Ctrl + E`), and added vertical/horizontal frame separators.

### 3. Furniture & Props
* **Bookcase:** Combined multiple beveled cubes (`Mesh > Combine`).
* **Desk:** Beveled cube tabletop supported by cylindrical legs (`Subdivision Axis` adjusted).
* **Monitor & Accessories:** Extruded rear monitor stand, beveled the desk painting, sculpted a rounded rug (using top-face offsets for multi-material zones), a desk keyboard, books, and a mug (derived from a cylinder and pipe primitive).
* **Office Chair:** Set a cylinder's subdivision axes to `5` to extrude a 5-star wheeled base, attached a cushioned seat, backrest, and wheels.

### 4. Texturing & Materials
* Used **Hypershade** (`Window > Rendering Editors > Hypershade`) to generate **Lambert** shaders.
* Applied single materials to entire objects via middle-mouse drag or right-click `Assign Material to Selection`.
* Applied multi-material layouts to select faces (e.g., rug borders, book pages).

### 5. Lighting & Isometric Camera
* **Physical Sky Light:** Added via **Arnold Lights** to stream sunlight through the window (`Intensity: 5`, `Sun Size: 3`).
* **Area Lights:** Positioned a main ambient area light facing down (`Intensity: 300`) and subtle backlights behind the monitor screen.
* **Isometric Camera:** Created a new Camera (`Create > Cameras > Camera`), enabled **Orthographic** view, set rotations (`Rotate Y: 45°`, `Rotate X: -20°`), and rendered using the Arnold renderer.

---

## Getting Started

1. Open **Autodesk Maya**.
2. Set up your project workspace (`File > Set Project`).
3. Follow the steps above or open the provided project files to explore the scene topology and lighting setup.
