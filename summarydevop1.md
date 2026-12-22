# CSSVEC: summary of the work so far

CSSVEC is a pure-CSS framework: custom `<vec-*>` tags, no JavaScript. It turns equations into CSS using `calc()`, custom properties, counters and 3D transforms. The goals were generality (formulas, not presets), the widest browser support that's practical, one stylesheet holding everything, and demos that link only the stylesheet and carry "Expect:" lines.

**Status: nothing has been run in a real browser by me.** This chat has no browser. Every file below was written by reasoning, plus a few inline previews. Treat "works" as "designed to work".

---

## 1. Architecture

- **Macro pattern.** Shortcuts are custom properties computed per element from input properties. This works without `@function`. `@function` versions exist only as optional Chromium-only sugar.
- **Fallbacks.** `@supports` blocks cover browsers without trig or `pow`/`hypot`. Where possible, values are baked as plain numbers.
- **Counters as readouts.** `counter-reset` takes `calc()` values, and `content: counter(x)` prints numbers, so results can be shown with no JavaScript.
- **Registered properties.** `@property` is used for golden-ratio constants and for animated angles (`--vec-t`, `--vec-phase`, `--vec-ang`, `--vec-spin`).
- **Layers.** `index.css` declares `@layer vec.mv, vec.series, vec.lineage, vec.ops, vec.drift, vec.shader, vec.gradient` and imports each module in order.

---

## 2. Modules

| File | What it does |
|---|---|
| `00-core.css` | Root variables (`--vec-r`, `--vec-node`, `--vec-line`, `--vec-ink`, `--vec-fill`, `--vec-tau`) and base `vec-node` styling |
| `10-golden.css` | Golden ratio, raw constants (φ = 1.618033988749895, φ⁻¹, golden angle 137.50776405003785°, √5), golden rectangles, Fibonacci via Binet, phyllotaxis seeds and spiral |
| `20-topology.css` | Network layouts: ring, star, bus, grid, graph with `vec-edge` (hypot/atan2), `vec-euler` (V − E + F presets), `vec-count` |
| `30-curves.css` | Parametric curves: circle, ellipse, Lissajous, rose, cardioid, spiral |
| `40-calculus.css` | Geometric calculus: central-difference derivatives, tangent, curvature, Green's-theorem area. Needs `@function` (recent Chromium) |
| `60-multivector.css` | Hestenes Cl(3,0) multivector product in 8 components |
| `70-series.css` | Geometric series: partial sums, infinite sum, bars |
| `80-lineage.css` | Timeline positioned on a log scale |
| `ops/macros.css` | Universal shortcuts: dot, wedge, angle, length, distance, heading, lerp, polar, rotate, triangle, derivatives, curvature, series terms, ring and grid helpers |
| `ops/fallback.css` | `@supports not` fallbacks for no trig and no `pow`/`hypot` |
| `ops/sugar-function.css` | Optional `@function` versions of all shortcuts |
| `drift/ops.css`, `drift/scene.css` | Drift physics as properties: forward and lateral components, slip, tire force, skid, damping, E×B drift. Scene tags `vec-track`, `vec-body`, `vec-arrow` |
| `shader/shader.css` | `vec-canvas` of `vec-px` cells as a pixel shader: gradient, plasma, checker, golden, Mandelbrot |
| `gradient/*` | Gradient stop formulas: 9 stops, positions from gamma, golden and smoothstep curves, cosine, golden and heat palettes, radial and conic types |
| `90-defaults.css` | `--i` numbering for ring, series and star children, multivector blade attributes, golden defaults, corrected double-torus preset |
| `95-fill.css` | Filled curves (waves, dunes, ridges) by Catmull-Rom spline polygons, layered with golden-ratio spacing, sliding seamlessly |
| `96-shape.css` | Closed polar shapes from 12 mirrored radii, with star, flower, gear and blob presets |
| `97-plane.css` | Vector plane: free inputs, `a∧b` area parallelogram, rays, dot product, optional rotation sweep |
| `98-topology3d.css` | 3D and algebraic topology (section 3 below) |
| `99-matrix.css` | 2D affine matrix algebra (section 4 below) |

---

## 3. 98-topology3d.css (3D and algebraic topology)

**Original content**
- `vec-homology`: Betti numbers and χ for disk, sphere, torus, genus 2 and 3, Möbius, projective plane, Klein, S³, T³, solid torus, RP³.
- `vec-platonic`: V, E, F and χ from the Schläfli symbol {p,q}.
- `vec-stage`, `vec-cube`, `vec-torus3d`: 3D scenes using `perspective` on the stage and `preserve-3d` on the child.

**Added this session**
- **Band surfaces (`vec-band`).** An annulus with `--tw` half-twists built from 16 planks. Each plank is `rotateZ · translateX · rotateY`. The planks have blue fronts and red backs. Presets: annulus, Möbius, twisted, triple. Readout: boundary circles, orientability, χ = 0. Odd twists give one-sided surfaces with 1 boundary circle.
- **Ball knot (`vec-knot` with `vec-bead`).** A (p,q) torus knot as shaded balls that always face the camera. It has a depth-fog layer, a ground shadow, and inputs `--tube`, `--tilt`, `--sat`, `--bg`. Presets: trefoil, cinquefoil.
- **Baked trefoil.** The same ball knot with stored positions: 16 beads per lobe, three lobes rotated 0°, 240° and 480°.
- **Knot theory readout.** For T(p,q), p and q coprime: crossings = min(p(q−1), q(p−1)); genus = unknotting number = (p−1)(q−1)/2; braid index = min(p,q); π₁ = ⟨x, y | xᵖ = yᵠ⟩. Computed with `calc()` and shown with counters.
- **Computed plank knot.** Planks (`vec-seg`) get a full `matrix3d` per plank. Its columns are width, tangent, torus-surface normal and curve point, and all are computed from trig. Each plank has three crossed fins (own face, `::before` at 60°, `::after` at 120°) for a star-shaped cross-section. Needs `sin/cos`, `hypot()`, `abs()` and `@property`.
- **Cross-browser baked plank trefoil.** The same planks with stored matrices (hand-computed): 16 planks per lobe, with axes `t`, `e`, `w` and length `--L` per plank. The lighting is a fixed light in the knot's own frame using plain `calc()`. No trig, `hypot`, `abs` or `@property`. Add `turn` to `vec-ring` for a spin that needs no `@property`.

**Hand-computed numbers.** The 16 plank matrices were computed without a shell. I checked that each width, tangent and normal triple has unit length and that tangent ⊥ normal for several planks. A wrong sign would still be possible.

---

## 4. 99-matrix.css (matrix algebra)

- **`vec-apply`**: any 2D affine transform from `--m11…--m23`, absolutely positioned. Nested `vec-apply` multiplies matrices natively.
- **`vec-matmul`**: inputs `--a11…--a23` and `--b11…--b23`. Outputs the product `--c11…--c23`, determinants `--dA --dB --dC`, and the inverse `--i11…--i23`. Glyph overlays: source (grey), browser product (blue), calc product (red), inverse (green). Readout shows det A, det B and det(AB).
- **`vec-cover`** (appended): deck transformations of the universal cover. Row j is the matrix `[[s^j 0 j·e·(1+s)/2],[0 1 j·h],[0 0 1]]`. Presets: torus, skewed torus, Klein bottle (glide reflection, det = −1, rows mirrored in red). It shows π₁ and the fundamental domain.
- **Limits:** singular matrices (det = 0) give an invalid inverse. 2D affine only. No eigenvalues or general N×N.

---

## 5. Demos

All demos link only `index.css` and carry "Expect:" lines.

`demo.html`, `demo-fill.html` (ocean waves and dunes), `demo-dividers.html`, `demo-gradients.html`, `demo-algebra.html`, `demo-network.html`, `demo-vectors.html`, `demo-topology3d.html` (with the band demo appended), `demo-matrix.html` (with cover rows appended), `demo-algtop3d.html` (bands and tube knots), `demo-knot.html` (knot theory and the baked planks), `demo-knot3d.html` (cube, torus3d and two views of the trefoil).

**Files I created and then withdrew:** `9a-cover.css`, `9b-chain.css`, `9c-band.css`. You didn't want new modules, so their content went into `98-topology3d.css` and `99-matrix.css`. `vec-chain` was dropped because `vec-homology` already covers Betti numbers.

---

## 6. Browser requirements

| Piece | Needs | Works from |
|---|---|---|
| Baked planks, `vec-cover`, band presets | custom properties, `calc()` arithmetic, `matrix3d`, `preserve-3d`, `hsl()` | Firefox 66+, Chrome 87+, Safari 14.1+ |
| Band with a custom `--tw` | adds `sin()` | 2022+ browsers |
| Ball knot | `sin/cos`, animated `@property` | Firefox 128+, Chrome 85+, Safari 16.4+ |
| Computed plank knot, cinquefoil | `sin/cos`, `hypot()`, `abs()`, `@property` | Firefox 128+, Chrome 120+ |

Only the baked plank trefoil is built to the "works everywhere" rule. The ball knot and the computed planks fail badly in older browsers instead of falling back.

---

## 7. Known issues

1. **Knot looked flat in Firefox.** Diagnosis in section 8. The fix is below, not yet confirmed.
2. **Ring and grid edges** are drawn from node centres, over the node circles.
3. **`20-topology.css`** still has the wrong double-torus preset (`--F:18`). Change the source line to `--F:20`. `90-defaults.css` overrides it.
4. **Lineage arrows** are not drawn.
5. **Dark mode** is not wired. The knot readout now uses `currentColor`.
6. **Drift animation** has no reduced-motion rule.
7. **Shader and seed demos** need one element per cell. There is no generator, since the framework has no JavaScript.
8. **Not smooth.** The knot is faceted fins or overlapping balls, not a smooth surface like a rendered mesh.
9. **Gaps and flicker.** Baked planks meet exactly, so thin wedge gaps can show at sharp bends. Lengthening them caused flicker (z-fighting), so I chose gaps.
10. **Lighting.** The baked trefoil's light is fixed to the knot, so shading turns with it. The computed version lights from the screen but needs modern trig.

---

## 8. The flat-3D problem

**Symptom:** the knot looked flat and flickering in Firefox.

**What I got wrong, in order:**
- Rings were flat unshaded discs. Replaced by shaded balls, then by connected planks.
- Planks overlapped by 20% (z-fighting). Now exactly the spacing.
- Runtime `hypot()`, `abs()` and `@property` need very new browsers. Baked matrices fix that.
- The knot only spun about its own axis, which pointed at the camera. Changed to a vertical-axis turn.

**Current suspect:** `vec-knot` and `vec-band` use `overflow:hidden` with a rounded corner, and build perspective with `perspective()` inside the transform. The cube and torus use neither: no clipping, and a plain `perspective` property on the parent. Firefox is known to flatten 3D inside clipped boxes.

### Fix: replace these rules in `98-topology3d.css`

```css
/* band */
@keyframes vec-band-turn{
  from{ transform:rotateX(62deg) rotateZ(0deg); }
  to{   transform:rotateX(62deg) rotateZ(360deg); }
}
/* in the vec-band{...} rule: delete  overflow:hidden;  and add  perspective:900px;  */
vec-band > vec-ring{
  position:absolute; left:50%; top:calc(50% - 1rem); width:0; height:0;
  transform-style:preserve-3d; transform:rotateX(62deg);
  animation:vec-band-turn var(--speed) linear infinite;
}

/* knot */
@keyframes vec-knot-turn{
  from{ transform:rotateY(0deg)   rotateX(var(--tilt)); }
  to{   transform:rotateY(360deg) rotateX(var(--tilt)); }
}
/* in the vec-knot{...} rule: delete  overflow:hidden;  and add  perspective:700px;  */
vec-knot > vec-ring{
  /* keep the --ya --lz --lx --ly lines as they are, and change these: */
  transform:rotateX(var(--tilt)) rotateZ(var(--vec-spin, 25deg));
}
/* the reduced-motion rule for the band: transform:rotateX(62deg) rotateZ(25deg); */
```

The inline drawing I showed in chat uses exactly this pattern. If that drawing looks 3D in your browser and the page still doesn't, the cause is something in `index.css` or the page, not the knot.

---

## 9. Process notes

- Demos must not contain `<style>` or inline layout CSS. Helpers belong in the stylesheet. Inputs set through `style="--var:…"` are accepted.
- Don't add new modules for things that fit an existing file. Extend the existing file.
- Make features general, with free inputs, not restricted presets.


---

## X. ops/contextmenu.css (custom right-click menus)

**Status: written by reasoning, not run in a browser, same as everything else in this doc.**

- **`vec-ctxzone`**: wrapper element for anything that should get a custom context menu. Positions its child `vec-ctxmenu` absolutely.
- **`vec-ctxmenu`**: the menu itself — list items, `<hr>` dividers, `[disabled]` items, nested submenus via `:has()`. Styled from the existing `--vec-fill`, `--vec-ink`, `--vec-line` root variables, so it matches the rest of the framework without new tokens.
- **Honest limit:** CSS has no `:contextmenu` pseudo-class and cannot read cursor position. A true right-click intercept needs one inline `oncontextmenu="..."` attribute per zone (toggles `.vec-ctx-open` and sets `--vec-ctx-x`/`--vec-ctx-y` from `event.offsetX/Y`). This is the one place in the whole framework that isn't pure CSS.
- **`.vec-ctx-css` fallback**: a zero-JS variant using a hidden checkbox (same checkbox-hack pattern as elsewhere in the framework). Triggered by click/tap, not an actual right-click, but keeps the "no JavaScript" rule intact for anyone who needs it.
- **Submenus** need `:has()` — Safari 15.4+, Firefox 121+, Chrome 105+. Should be added to the browser requirements table (section 6) as its own row.

**Wiring:** adds `vec.ctx` to the `@layer` order in `index.css` (after `vec.ops`, before `vec.drift`), and one `@import "ops/contextmenu.css" layer(vec.ctx);` line.

**Not yet done:**
- No `demo-contextmenu.html` written yet — should follow the existing demo convention (link only `index.css`, "Expect:" lines, no inline `<style>`).
- Submenu positioning hasn't been checked against a right-edge-of-screen case (could overflow viewport, nothing clamps it).
- The inline `oncontextmenu` handler closes on next document click but has no Escape-key dismissal and no handling for opening a second menu while one is already open elsewhere on the page.
