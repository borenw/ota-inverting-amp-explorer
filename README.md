# OTA Inverting Amplifier — Vo/Vi Explorer

<p align="center">
  <img src="Ch.%20Miller%20Compensation.png" alt="Miller compensation — pole splitting via the compensation capacitor across the OTA gain stage" width="900">
</p>

> **Miller compensation** — the feedback capacitor splits the poles; the transconductance-fed zero it creates is the same **LHP → ∞ → RHP** zero this tool explores.

An interactive, single-file explorer for an **operational-transconductance-amplifier (OTA)** inverting stage. It plots the closed-loop gain $|V_o/V_i|$ against $1/R_{sw}$, $1/R_i$, or the transconductance $g$, and shows how a **feedback zero migrates from the left-half-plane, through infinity, into the right-half-plane** (the transmission null / notch) as $g\,R_f$ crosses $1$.

<p align="center">
  <img src="docs/concept-sketch.svg" alt="Concept sketch: OTA inverting amp; the feedback zero moves LHP → ∞ → RHP as g·Rf crosses 1" width="900">
</p>

> The sketch above is a clean redraw of the original hand drawing. To use your own photo instead, drop it in `docs/` and update the image path in this README.

**▶ Live interactive tool:** https://borenw.github.io/ota-inverting-amp-explorer/  
**📄 Single file:** [`index.html`](index.html) — no build, no dependencies beyond two CDNs (MathJax for the formulas, none for the plot, which is drawn on a plain `<canvas>`).

<p align="center">
  <img src="docs/preview.png" alt="Screenshot of the interactive tool showing three color-coded curves" width="820">
</p>

---

## 1. Circuit & transfer function (OTA model)

Here **g is a transconductance** (units A/V), so the amplifier output is a **current**, not a voltage: the OTA injects $I_{out}=g\,(V_+-V_-)=-g\,V_x$ into node $V_o$. Input $R_i$ runs from $V_i$ to the summing node $V_x$ (– input); the feedback $R_z+R_{sw}$ runs from $V_o$ back to $V_x$; $R_{sw}$ is the swept variable resistor. Let $R_f=R_z+R_{sw}$.

KCL at $V_o$: $-g V_x=(V_o-V_x)/R_f \Rightarrow V_o=V_x(1-gR_f)$.  
KCL at $V_x$: $V_i=V_x(1+gR_i)$. Dividing:

$$\frac{V_o}{V_i}=\frac{1-g\,(R_z+R_{sw})}{1+g\,R_i}$$

Every product $g R$ = (A/V)(Ω) is dimensionless, so $V_o/V_i$ is unitless. The ideal limit $g\to\infty$ gives $V_o/V_i\to-(R_z+R_{sw})/R_i$, and there is a **transmission null** wherever $g R_f = 1$ (the numerator vanishes).

## 2. Critical conditions

Three regimes of $g$ define the three color-coded curves in the tool — distinguished by **where the null** ($gR_f=1$) sits relative to the swept resistor.

| Curve | Condition | $V_o/V_i$ | Null location ($gR_f=1$) |
|---|---|---|---|
| ⚫ **Ideal** | $g\to\infty$ | $-\dfrac{R_z+R_{sw}}{R_i}$ | no null (max gain) |
| 🔵 **Critical** | $g=1/R_z$ | $-\dfrac{R_{sw}}{R_i+R_z}$ | null at $R_{sw}=0$ (edge) |
| 🔴 **Under** | $g<1/R_z$ | $\dfrac{1-g(R_z+R_{sw})}{1+g R_i}$ | null at $R_{sw}=\tfrac1g-R_z>0$ (inside sweep) |

As $g$ drops below $1/R_z$, the null $R_f=1/g$ moves out to a **positive** $R_{sw}=\tfrac1g-R_z$, so the dip migrates into the visible range. At exactly $g=1/R_z$ the null sits at $R_{sw}=0$; for $g\to\infty$ there is no null.

## 3. Key insight — the zero migrates LHP → ∞ → RHP

This is what the front sketch captures. Comparing $1/g_m$ against the tapped feedback resistance sets the sign of the feedback zero:

- **$1/g_m <$ tap** → left-half-plane zero — gentle roll-off.
- **$1/g_m =$ tap** → zero at infinity — the output polarity flips.
- **$1/g_m >$ tap** → right-half-plane zero — a sharp notch (the transmission null) appears in the response.

## Features

- Sweep the x-axis as **$1/R_{sw}$**, **$1/R_i$**, or **$g$**.
- Independent sliders for $g$, $R_z$, $R_i$, $R_{sw}$ (the two not being swept stay fixed).
- **Three color-coded curves**: $g\to\infty$ (ideal), $g=1/R_z$ (critical), and the slider $g$ (under, with its null marked).
- **Log** or **linear** axes, plus a **dB** y-axis (20 dB primary grid) for a Bode-style view.
- Wide, view-aware x-range (curves fill the plot at any zoom).
- **Ctrl + scroll** to zoom at the cursor · **drag** to pan (left-drag on a trackpad, or middle-mouse) · **double-click** to reset zoom.
- Live asymptote/limit table that updates with the sweep variable.

## Run locally

No build step — it's one self-contained HTML file.

```bash
git clone https://github.com/borenw/ota-inverting-amp-explorer.git
cd ota-inverting-amp-explorer
# open index.html in any browser, or serve it:
python3 -m http.server 8000    # then visit http://localhost:8000
```

## License

[MIT](LICENSE) — content is provided as-is for educational use.
