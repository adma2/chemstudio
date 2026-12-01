# ChemStudio ⬡

**English** | [Español](README.es.md)

> **Web-based chemical editor for reaction schemes and Chemistry Olympiad problems**

ChemStudio lets you draw organic synthesis routes and turn them into Olympiad-style problems. It supports chair conformations, arrows with reagents, unknown-compound boxes, an abbreviations box and valence checking. It runs entirely in the browser, with nothing to install.

### **[▶ Try ChemStudio online](https://adma2.github.io/chemstudio/)**

![ChemStudio screenshot showing a synthesis scheme starting from glucose](docs/screenshot-v1.4.png)

> **Note:** the user interface is currently in Spanish. Button names are given below in English, with the Spanish label in parentheses so you can find them in the app.

---

## Getting started

**Online:** go to [adma2.github.io/chemstudio](https://adma2.github.io/chemstudio/). Each user works on their own copy in their browser. To keep a drawing, use **Save** (*Guardar*, JSON) or export it to SVG/PNG.

**On your computer:** download the repository and open `index.html` in Chrome, Edge or Firefox. If you have Python installed, you can run a local server:
```bash
python server.py
```
Your browser will open at `http://localhost:8080/index.html`.

---

## Features

### Drawing molecules
- **Fixed-length bonds** that snap to 30° angles.
- **Click a bond** to cycle through single → double → triple → solid wedge → hashed wedge → wavy.
- **Automatic labels**: heteroatoms show their hydrogens based on their bonds (`OH`, `NH2`, `O`, `N`…) and are placed on the correct side (`HO–` / `–OH`).
- **Automatic formal charges** for ammonium, nitro, pyridinium, oxonium, etc.
- **Ring templates**: benzene, cyclohexane and cyclopentane. Rings can be fused by clicking on a bond (e.g. benzene → naphthalene).
- **Quick groups and protecting groups**: OMs, OTs, OAc, OBn, Ph, COOMe, TBDPS…

### Chair conformations
- **Cyclohexane** and **pyranose** chairs drawn in the style used in IChO exams (front edge in bold).
- When you click a vertex or draw a bond from it, the substituent follows the free **axial** or **equatorial** direction.
- The `C` key toggles between the normal chair and the ring-flipped chair.

### Arrows and reaction schemes
- Arrows of any length, snapping to 0°, 45°, 90°…
- **Branching**, **converging**, **L-shaped** and **dashed** arrows.
- **Reagents above and below** the arrow, with automatic subscripts (`H2O` → H₂O) and step numbering (`1) NaH, BnCl`).
- You can draw a **molecule on top of the arrow** (for example, a diene for a Diels–Alder reaction).
- **Fit Scheme** (*Encajar Esquema*), **Center Between Arrows** (*Centrar entre Flechas*), **Align** (*Alinear*) and **Distribute** (*Distribuir*) to tidy up the drawing.
- **Align Cores** (*Alinear núcleos*): vertically aligns the ring centers of the molecules in each row (benzene, naphthalene, indole fused to its pyrimidine…); arrows and “+” signs are placed at that height, and molecules without rings are centered on it. Fit Scheme also aligns rows this way.

### Problem Mode
- Frames each molecule in the route with a box and turns standalone letters into **unknowns** (A, B, C…), following the order of the arrows.
- **Multiple reactants with “+”** (`1a + 2a → 3a`): with a box selected, *Add another reactant* (*Añadir otro reactivo*) places a new one next to it and moves the arrow aside. **Fit Scheme** keeps them together.
- Dashed **reference box** (`R` key) for defining abbreviations: `Ac = H3C-C(=O)~ | Bn = PhCH2~ | Py = Piridina`.

### Chemistry validation
- Highlights in red any atom with more bonds than allowed and shows a warning in the status bar.

### Export
- **Vector SVG** for Word or LaTeX.
- **300 DPI PNG** for printing or pasting into a text editor.
- **Save / Open** projects in JSON format.
- **Dark mode** and **black-and-white mode** for exams.
- Gallery of ready-to-load **examples** (*Ejemplos*).

---

## Keyboard shortcuts

With the cursor over an atom (or with atoms selected):

| Key | Action |
|---|---|
| `1` | Sprout a bond: methyl → isopropyl → tert-butyl |
| `C`, `O`, `N`, `S`, `P`, `F`, `I`, `H` | Change the element |
| `L` / `B` / `K` | Chlorine / Bromine / Silicon |
| `G` | Apply the group typed in the panel (OMs by default) |
| `+` / `-` / `0` | Increase, decrease or reset the formal charge |
| `:` | Add lone pairs |

With the cursor over a bond:

| Key | Action |
|---|---|
| `1` | Cycle single → double → triple |
| `2` / `3` | Double / triple |

Tools (with the cursor not over an atom):

| Key | Tool |
|---|---|
| `V` or `S` | Select |
| `B` | Bond |
| `A` | Arrow |
| `C` | Chair |
| `T` | Text |
| `R` | Reference box |
| `E` | Eraser |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste |
| `Delete` | Delete the selection |
| Right-click + drag | Pan the canvas |
| Mouse wheel | Zoom |

---

## For developers

The source code lives in `js/` as plain JavaScript ES modules, with no frameworks or external dependencies. The page loads `js/bundle.js`, which combines all the modules so the app also works when `index.html` is opened directly without a server. **Do not edit `bundle.js` by hand**: after changing anything in `js/`, regenerate it with:

```bash
node build_bundle.mjs
```

Tests (require Node.js):

```bash
node test/chem_tests.mjs
node test/test_dark_mode.mjs
```

---

## License

[MIT](LICENSE) © Ángel Munguía
