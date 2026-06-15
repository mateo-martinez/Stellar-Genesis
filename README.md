# Stellar Genesis

**An interactive, physics-first guide to how stars and their disks are born.**

Stellar Genesis is a single, self-contained HTML page that walks a reader from a cold molecular cloud all the way to a main-sequence star and its planetary system. It pairs real astrophysics — the Jeans criterion, free-fall collapse, blackbody spectra — with live calculators, an interactive spectral energy distribution, and drill-down profiles of real young stars. Hover (or tap) almost anything for a plain-language explanation.

---

## Highlights

- **Zero build step.** One `.html` file. No frameworks, no bundler, no server. Open it and it runs.
- **Real, working physics.** The calculators evaluate the actual equations in SI units, not hard-coded numbers.
- **Help everywhere.** A unified tooltip system explains every term and variable (hover on desktop, tap on mobile).
- **Crisp formulas.** Equations are typeset with KaTeX.
- **Responsive & accessible.** Works down to mobile, respects `prefers-reduced-motion`, and keeps keyboard focus visible.

---

## Sections

| Section | What it covers |
|---|---|
| **Formation** | Gravity-vs-pressure overview and an interactive Class 0–III lifecycle timeline with characteristic durations. |
| **Jeans criterion** | Jeans mass and Jeans length, with a "Will it collapse?" calculator (temperature, density, cloud mass → verdict). |
| **Free-fall** | The free-fall collapse time `t_ff`, an animated collapsing sphere, and the runaway / inside-out idea. |
| **Disks** | Protoplanetary disk components (gas, dust, ices, temperature gradient) and the `T(r) ∝ r^−3/4` profile. |
| **IR detection** | A live spectral energy distribution (SED). Toggle a disk on and watch the infrared excess appear over the stellar photosphere. |
| **Real stars** | Drill-down profiles for the Sun, T Tauri, HL Tau, TW Hya, β Pictoris, Fomalhaut, AB Aurigae, and Proxima Centauri. |
| **Nebular theory** | The six-step assembly of the Solar System and a snow-line visual explaining the terrestrial/giant-planet split. |
| **Reference** | Key formulas and a glossary. |

---

## How to use it

1. Open `stellar-genesis.html` in any modern browser (Chrome, Firefox, Safari, Edge).
2. Use the top navigation to jump between sections; a progress bar tracks scroll position.
3. Drag the sliders in the **Jeans**, **Free-fall**, and **IR detection** panels to see results update live.
4. Click any star card in **Real stars** to open its full profile (parameters, IR signature, lifetime estimate).
5. Hover or tap any dotted term or `?` chip for an explanation.

> An internet connection is recommended on first load so the page can fetch KaTeX and the web fonts from their CDNs. The page still works offline, but formulas fall back to plain text and fonts to system defaults.

---

## The physics

All calculators use SI units internally. Order-of-unity factors in the Jeans relations vary between textbooks; this page uses the energy/virial form and notes that in the UI.

**Jeans mass** — the critical mass above which a clump collapses:

```
M_J = (5 k_B T / (G μ m_H))^(3/2) · (3 / (4π ρ))^(1/2)
```

**Jeans length** — the critical size:

```
λ_J = sqrt( 15 k_B T / (4π G μ m_H ρ) )
```

**Free-fall time** — pressure-free collapse timescale (depends on density alone):

```
t_ff = sqrt( 3π / (32 G ρ) )
```

**Planck function** — blackbody emission, drives the SED:

```
B_λ(T) = (2 h c² / λ⁵) · 1 / (exp(h c / (λ k_B T)) − 1)
```

**Main-sequence lifetime** — used for the star profiles (from `L ∝ M^3.5` and fixed fuel fraction):

```
t_MS ≈ 10¹⁰ yr · (M / M_⊙)^(−2.5)
```

Symbols: `k_B` Boltzmann constant · `G` gravitational constant · `T` temperature · `μ` mean molecular weight (≈ 2.3 for molecular gas) · `m_H` hydrogen mass · `ρ` mass density · `λ` wavelength · `h` Planck constant · `c` speed of light · `M_⊙` solar mass.

The disk SED is modelled as a sum of blackbody annuli spanning the inner and outer disk temperatures, area-weighted for a `T(r) ∝ r^−3/4` profile, producing the broad infrared excess seen in real disks.

---

## Tech stack

- **HTML + CSS + vanilla JavaScript** — no dependencies bundled in.
- **[KaTeX](https://katex.org/)** (via cdnjs) for formula rendering.
- **Google Fonts** — Space Grotesk (display), Inter (body), JetBrains Mono (data/formulas).
- **Canvas 2D** for the hero cloud animation, the free-fall collapse, and the SED plot.

No `localStorage`, cookies, analytics, or external data calls beyond the font and KaTeX CDNs.

---

## Design notes

The palette is derived from the physics of the page: a temperature → colour axis running from hot blue-white photospheres, through cool blue molecular gas and warm amber dust, to the reddish glow of reprocessed infrared. The "infrared excess" is, quite literally, a colour in the palette.

---

## Customising

Everything lives in one file:

- **Colours, type, spacing** — the `:root` CSS variables near the top.
- **Lifecycle stages** — the `STAGES` array in the script.
- **Star profiles** — the `STARS` array (add an object to add a card).
- **Physical constants** — the constants block at the top of the script.

---

## A note on accuracy

Stellar Genesis is a teaching tool. Stellar parameters, ages, distances, and lifetimes are representative order-of-magnitude values drawn from the literature and rounded for clarity; the SED is a simplified physical model, not a radiative-transfer fit. Use it to build intuition, not as a data source for research.

---

## License

Provided for educational use. Attribution appreciated.
