# Bézier Curve Editor

> 计算几何课程大作业 —— 交互式 Bézier 曲线编辑器

A browser-based interactive Bézier curve editor supporting arbitrary-degree curves with de Casteljau visualization, degree elevation/reduction, curve splitting, curvature comb, and full zoom/pan controls.

---

## Features

### Core Bézier Operations

| Feature | Description |
|---------|-------------|
| **Arbitrary-degree Bézier** | Support from linear to high-degree curves |
| **Control point editing** | Click to add, drag to move, double-click or right-click to delete |
| **Degree elevation** | Increase degree by 1 while preserving curve shape exactly |
| **Degree reduction** | Decrease degree by 1 with blended forward/backward approximation |
| **Curve splitting** | Split curve at arbitrary parameter _t_ via de Casteljau |
| **de Casteljau visualization** | Interactive slider showing the recursive interpolation process |
| **Curvature comb** | Visualize curvature magnitude along the curve |

### View Controls

| Feature | Operation |
|---------|-----------|
| **Zoom** | Scroll wheel (centered on cursor), 0.05× ~ 50× |
| **Pan** | Middle mouse drag or Ctrl + left-click drag |
| **Fit view** | Toolbar button or press `F` |
| **Grid** | Adaptive grid spacing based on zoom level |

### Data

| Feature | Description |
|---------|-------------|
| **Export** | Download control points as JSON |
| **Import** | Upload JSON to restore a saved curve |
| **World coordinates** | Origin at canvas center, Y-axis up (math convention) |

---

## Usage

Open `bezier-editor.html` in any modern browser. No build step, no dependencies.

### Mouse

| Action | Result |
|--------|--------|
| Click empty space | Add control point (in _Add_ mode) |
| Drag control point | Move point, curve updates in real-time |
| Double-click control point | Delete point |
| Right-click control point | Context menu (delete / split here) |
| Shift + click | Multi-select control points |
| Scroll wheel | Zoom in/out |
| Middle drag / Ctrl + drag | Pan |

### Keyboard

| Key | Action |
|-----|--------|
| `Delete` / `Backspace` | Delete selected points |
| `Escape` | Deselect all, switch to Add mode |
| `F` | Fit curve to window |

### Toolbar

| Button | Function |
|--------|----------|
| **添加 / 选择** | Toggle between add-point and select-only modes |
| **升阶** | Increase degree by 1 |
| **降阶** | Decrease degree by 1 |
| **分割** | Split curve at specified _t_ |
| **de Casteljau** | Toggle recursive interpolation overlay |
| **曲率梳** | Toggle curvature visualization |
| **阴影** | Toggle curve glow effect |
| **适应窗口** | Reset zoom/pan to fit view |
| **重置** | Restore default cubic Bézier |
| **导出 / 导入** | Save/load JSON |

---

## Mathematical Background

### Bézier Curves

A Bézier curve of degree _n_ is defined by _n_ + 1 control points **P**₀, **P**₁, ..., **P**ₙ:

<p align="center">
  <b>C</b>(<i>t</i>) = Σ<sub><i>i</i>=0</sub><sup><i>n</i></sup> <i>B</i><sub><i>i</i>,<i>n</i></sub>(<i>t</i>) · <b>P</b><sub><i>i</i></sub>, &emsp; <i>t</i> ∈ [0, 1]
</p>

where _B_<sub>_i_,_n_</sub>(_t_) are the **Bernstein polynomials**:

<p align="center">
  <i>B</i><sub><i>i</i>,<i>n</i></sub>(<i>t</i>) = C(<i>n</i>, <i>i</i>) · <i>t<sup>i</sup></i> · (1 − <i>t</i>)<sup><i>n</i>−<i>i</i></sup>
</p>

### de Casteljau Algorithm

The de Casteljau algorithm evaluates a Bézier curve through repeated linear interpolation:

1. Start with the original control points as layer 0
2. For each subsequent layer: interpolate between adjacent points at parameter _t_
3. The single point in the final layer is **C**(_t_)

```
Layer 0:  P₀ ──── P₁ ──── P₂ ──── P₃
              ╲       ╲       ╲
Layer 1:       Q₀ ──── Q₁ ──── Q₂
                  ╲       ╲
Layer 2:           R₀ ──── R₁
                      ╲
Layer 3:               C(t)
```

This algorithm also naturally yields the two sub-curves when splitting at _t_ (left: first points of each layer; right: last points reversed).

### Degree Elevation

Given degree-_n_ control points **P**₀, ..., **P**ₙ, the degree-(_n_+1) control points **Q**₀, ..., **Q**<sub>_n_+1</sub> that produce the **identical** curve are:

<p align="center">
  <b>Q</b>₀ = <b>P</b>₀, &emsp; <b>Q</b><sub><i>n</i>+1</sub> = <b>P</b><sub><i>n</i></sub>, &emsp; <b>Q</b><sub><i>i</i></sub> = (<i>i</i>/(<i>n</i>+1))·<b>P</b><sub><i>i</i>−1</sub> + (1 − <i>i</i>/(<i>n</i>+1))·<b>P</b><sub><i>i</i></sub>
</p>

### Degree Reduction

Reducing from degree _n_ to _n_−1 is an approximation problem. This editor uses a **blended forward/backward** approach:

1. **Forward pass**: <b>F</b><sub><i>i</i></sub> = (_n_·<b>P</b><sub><i>i</i></sub> − <i>i</i>·<b>F</b><sub><i>i</i>−1</sub>) / (_n_ − <i>i</i>)
2. **Backward pass**: <b>B</b><sub><i>i</i></sub> = (_n_·<b>P</b><sub><i>i</i></sub> − (_n_−<i>i</i>)·<b>B</b><sub><i>i</i>+1</sub>) / <i>i</i>
3. **Blend**: <b>Q</b><sub><i>i</i></sub> = α·<b>F</b><sub><i>i</i></sub> + (1−α)·<b>B</b><sub><i>i</i>+1</sub>, where α transitions from 1 to 0

This minimizes the error accumulation inherent in single-direction reduction.

### Curvature

<p align="center">
  κ(<i>t</i>) = |<b>C</b>′(<i>t</i>) × <b>C</b>″(<i>t</i>)| / |<b>C</b>′(<i>t</i>)|³
</p>

The curvature comb visualizes κ(_t_) as lines perpendicular to the curve, scaled so the maximum curvature on the curve produces a comb of approximately 8% of the viewport height.

---

## Technical Stack

- **Single-file HTML** — zero dependencies, no build step
- **Canvas 2D API** — all rendering via native browser API
- **Pure JavaScript** — Bézier math implemented from scratch (no libraries)

---

## Project Structure

```
bezier-editor/
├── bezier-editor.html   # Complete application (HTML + CSS + JS)
└── README.md            # This file
```

---

## License

This project is created for the Computational Geometry course assignment.
