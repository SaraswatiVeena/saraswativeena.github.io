# Veena Fret Position and Height Explorer

Interactive calculator for **Saraswati veena** (and similar fretted strings) fret **placement**, **pitch**, and **fret height / buzzing**.

Live page: this folder’s `index.html` (single file: HTML + CSS + JS, no build step).

---

## What it is for

A veena has a long scale, a **sloped string** (nut lower than the bridge), and **24 metal frets set in wax**. Unlike a guitar, those frets are not a factory-fixed 12-tone equal temperament (12-TET) grid. Players and makers shift them for **just intonation** and raga-specific intervals.

This tool lets you:

1. Start from 12-TET fret positions for a given scale length.
2. Nudge each fret’s **spacing** (mm) and hear / see the resulting frequencies and cents vs 12-TET.
3. Switch note names between **Western** and **Carnatic**, with a chosen **Sa**.
4. In a **side profile**, set each fret’s **height** and inspect clearance to the open string and to the line from the previous fret to the bridge (buzzing).
5. Save / load a JSON snapshot of the setup.

It is also usable for guitar, bass, ukulele, etc., by changing scale length, string count, and open frequencies.

---

## Layout (top to bottom)

| Section | Role |
|---|---|
| Header | Purpose copy |
| **Fretboard View** | Top-down schematic: strings, frets, notes, Hz, spacer inputs, cents |
| **Fretboard Height Profile** | Side-view SVG: nut, bridge, string, fret posts, wax-bed arcs, deltas, height inputs |
| **Instrument Setup** | Scale length, nut/bridge height, string count, fret count |
| **String Tuning** | Open-string frequencies (Hz) |
| **Configuration** | Intonation preset, note system, Sa, save/load JSON |
| Buttons | Start Audio, Reset to Default |
| Footer | Link back to site home |

Side-view extras: **magnifier** (4× loupe) and **toggle fret lines** (eye icon). A **2 cm × 1 cm** calibration rectangle is drawn so on-screen millimetres can be checked against a ruler if the display scale is known.

---

## Defaults (veena-like)

| Parameter | Default | Notes |
|---|---|---|
| Scale length | **885 mm** | Nut-to-bridge vibrating length used in the 12-TET formula |
| Frets | **24** | Plus the nut as index 0 |
| Strings | **4** | Highest pitch drawn at the **bottom** of the fretboard (String 1) |
| Open strings (top → bottom) | Sa–Pa–Sa–Pa from String 1 | String 1 (Sa) is an ET note, default **D3 146.832 Hz**. Pa uses the chosen system's fret-7 ratio, not a fixed ET fifth. |
| Nut height | **30 mm** | Height of nut top above the baseline |
| Bridge height | **43 mm** | Height of bridge top; string slopes up toward the bridge |
| Note system | Western | Sa default index `2` → **D** (comment in code incorrectly says C) |
| Display scale | `mmToPixels = 7.3` | `3.65 * 2`; used only in the side view |

---

## Fretboard view — pitch and position

### 12-TET starting positions

Distance from the nut to fret \(n\):

\[
p_n = L \bigl(1 - 2^{-n/12}\bigr)
\]

`calculateStandardFretPosition(fret)` implements this with 4 decimal places. Index `0` is the nut (`p = 0`). Array `customFretPositions` is the live, editable copy.

Ideal 12-TET frequency at fret \(n\) on a string with open frequency \(f_0\):

\[
f_n^{\text{ET}} = f_0 \cdot 2^{n/12}
\]

### Actual frequency from a custom position

Treating the vibrating length as remaining string from fret to bridge:

\[
f = f_0 \cdot \frac{L}{L - p}
\]

This is the usual monochord / guitar formula (no inharmonicity, no extra stretching from pressing the string).

### Cents vs 12-TET

For each fret \(n > 0\), the label under the fret is:

\[
\text{cents} = 1200 \log_2 \bigl(f_{\text{actual}} / f_{\text{ET}}\bigr)
\]

using the **lowest** open string (`strings[0]`). Cents depend only on **position**, not on which string you pick, so that is fine.

### Spacer inputs

Each fret \(n \ge 1\) has a number box whose value is the **gap** \(p_n - p_{n-1}\) in mm. Changing it sets:

\[
p_n \leftarrow p_{n-1} + \text{new gap}
\]

Later frets **shift by the same delta**, so gaps after the edited fret stay the same. Positions are clamped so the last fret stays short of the bridge (`scaleLength - 0.1 mm`).

### Note names and colour

- Western names: nearest 12-TET pitch class from A4 = 440 Hz (`frequencyToNote`).
- Carnatic names: same 12 slots, rotated so the chosen Sa is `S`:

  `S, R1, R2, G1, G2, M1, M2, P, D1, D2, N1, N2`

  This is a **one-name-per-semitone** map (no dual labels such as R2/G1).
- Marker **colour** always follows the Western pitch class (`NOTE_COLORS`).
- Octave (12, 24, …) fret numbers are gold; guitar-style markers 3, 5, 7, 9, … are silver.

Click a **note disc**, **Hz label**, or **open-string Hz** to play a short plucked-ish tone (after **Start Audio** on mobile, where Web Audio must be unlocked by a gesture).

---

## Height profile — geometry and buzzing

SVG side view, millimetres mapped with `mmToPixels`. Origin of the drawing: left = nut, right = bridge, baseline at the bottom.

```
  nut top ●--------------------------------● bridge top     ← open string (straight)
          |                                |
          |   |  |  |  |  frets            |
          |   |  |  |  |                   |
  baseline ●--------------------------------●
```

### Fret height defaults

Until you edit them, each fret height is **linear interpolation** between nut and bridge along the scale:

\[
h_n = h_{\text{nut}} + (h_{\text{bridge}} - h_{\text{nut}}) \cdot \frac{p_n}{L}
\]

So by default fret tops lie on the open-string line (zero clearance). Raising/lowering a fret is how you study action. Changing nut or bridge height **keeps each fret’s offset** from that interpolated line, so custom action is not wiped.

### What the drawing shows

| Element | Meaning |
|---|---|
| Baseline | Fingerboard / reference zero |
| Vertical nut / bridge | Posts at `nutHeight` / `bridgeHeight` |
| Open string | Straight line nut-top → bridge-top |
| Fret post | Vertical line at \(p_n\), height \(h_n\), gold cap |
| Connecting line | From **this fret top** to the **bridge top** |
| Purple **Δ₁** | Clearance of this fret top vs the **open string** |
| Purple **Δ₂** | Clearance of this fret top vs the line from the **previous fret top** to the bridge |
| Height label / input | \(h_n\) in mm (3 d.p. on the input) |
| Top segment label | String-path length \(\sqrt{(\Delta p)^2 + (\Delta p \cdot \text{slope})^2}\) |
| Bottom segment label | Horizontal board gap \(p_n - p_{n-1}\) (same 1D scale as the fretboard spacer) |
| Dark arcs + hatch | Stylized **wax bed** between successive fret tops |
| Second grey line | Wax overlay, `nutHeight * 0.4` below the string (same depth as the hatch) |

### Deltas (buzzing)

SVG `y` increases downward. Raw difference is `(stringY - fretTopY) / mmToPixels`, then **sign-flipped** in `getDelta`:

- **Positive Δ** → fret top is **below** the reference line → air gap (good, if not huge).
- **Negative Δ** → fret top is **above** the line → string would hit this fret (buzz / choke).
- **Δ₁** answers: does the **open** string clear this fret?
- **Δ₂** answers: with the **previous** fret stopped, does the speaking string clear this fret on the way to the bridge?

That Δ₂ test is the useful one for a sloped, high-action instrument: each stopped note defines a new string line to the bridge, and the next fret must sit under it.

Height inputs are clamped between `min(nut, bridge)` and `1.5 * max(nut, bridge)`.

---

## Audio

`playNote(freq)` builds a 1-second buffer: sine partials 1…10 with exponential decay, then a 1 s gain fade. Debounce 100 ms. Nodes are tracked and disconnected on end / page unload.

**Start Audio** creates or resumes `AudioContext` (needed on iOS/Chrome autoplay policy) and plays a silent tick so mobile browsers unlock audio.

---

## Save / load JSON

**Save** downloads `{filename}.json` with:

`scaleLength`, `nutHeight`, `bridgeHeight`, `numberOfStrings`, `numberOfFrets`, `strings` (openFreq, position, name), `fretPositions`, `fretHeights`, `noteSystem`, `baseNoteIndex`.

**Load** restores those fields (with fallbacks), resizes string/fret arrays, then redraws both views. Missing `fretHeights` re-interpolates from nut and bridge.

---

## Code map (`index.html`)

All state is module-level `let`s. Redraw is full innerHTML replacement (fretboard) or SVG group clear (side view).

| Function | Role |
|---|---|
| `initializeStrings` / `updateStringControls` | Build `strings[]` and Hz inputs |
| `updateFretPositions` | Fill `customFretPositions` from 12-TET |
| `calculateStandardFretPosition` | \(L(1-2^{-n/12})\) |
| `frequencyToNote` | Pitch class / Carnatic syllable |
| `createFretboard` | DOM fretboard |
| `handleFretAdjustment` | Spacer → new \(p_n\), shift later frets; redraw both views |
| `syncFretArrays` | Grow/shrink position and height arrays |
| `playNote` / `cleanupAudioNodes` | Web Audio pluck |
| `initializeFretHeights` | Linear nut→bridge heights |
| `updateSideView` | Full side-view SVG + overlay inputs |
| `getIntersectionHeight` | Linear interpolate a line at x |
| `getDelta` | Signed clearance, mm |
| `addHeightInput` | Overlay number box for \(h_n\) |
| `drawArc` | Wax-bed quadratic + hatch fill |
| `drawCalibrationSquare` | 20 mm × 10 mm ruler |
| `exportParameters` / `importParameters` | JSON snapshot |
| `resetToDefault` | Built-in veena-like preset |

`window.onload` runs the real init (`initializeStrings` → 12-TET positions → heights → both views).

Helpers: `syncFretArrays` (grow/shrink positions and heights), `scaleFretPositions` (keep temperament when \(L\) changes), `shiftFretHeightsForNutBridge` (keep custom action offsets), `applyIntonationPreset` (ratio sets from `veena.svg`).

---

## Intonation presets

Ratio sets are copied from `veena.svg` (frets 0–12). They are applied as

\[
p_n = L \bigl(1 - 1/r_n\bigr)
\]

using **this page’s** scale length \(L\) (default 885 mm). Open strings are **Sa–Pa–Sa–Pa** from String 1 (default ET **D3**). Pa is this system’s fret-7 ratio, not a stock ET fifth. The SVG’s 830 mm string and measured hertz values are not used as instrument setup.

Beyond fret 12 the same 12 degrees repeat, multiplied by the preset’s octave ratio (exactly \(2/1\) for the JI sets; the measured sets use their own slightly stretched octave).

| Preset | Source in `veena.svg` |
|---|---|
| 12-tone equal temperament | \(2^{n/12}\) (default) |
| Original Dr Pia S | Normalized measured frequencies |
| Measured-ratio reconstruction | JI + geometric-mean compromises (√405/16, …) |
| Vidya Shankar (Music Academy) | Published JI (upper R1 and D1) |
| Low-JI floor | Lower R1 / G2 / … 256/243, 10/9, … |
| Pythagorean ratio set | 3-limit (81/64, 729/512, …) |
| Another frequency system | Normalized 146.83 Hz frequency list |

Editing a spacer marks the setup **Custom**. Changing fret count or scale length while a named preset is selected recomputes from the ratios.

With four strings, highest to lowest (String 1 → 4):

\[
f_{\mathrm{Sa}} = 440\cdot 2^{(m-69)/12},\quad
f_{\mathrm{Pa}} = f_{\mathrm{Sa}}\cdot r_P / r_{\mathrm{oct}},\quad
f_{\mathrm{Sa}'} = f_{\mathrm{Sa}} / r_{\mathrm{oct}},\quad
f_{\mathrm{Pa}'} = f_{\mathrm{Sa}}\cdot r_P / r_{\mathrm{oct}}^2
\]

where \(r_P\) is the chosen system’s fret-7 (P) ratio and \(r_{\mathrm{oct}} = 2\). String 1 is chosen from ET note names (C2–C5).

---

## Behaviour notes (after the bug-fix pass)

- **Scale length** scales existing fret positions proportionally (`p * L_new / L_old`). Equal-temperament layouts stay ET; custom JI ratios stay the same.
- **Fret count** keeps existing positions/heights and appends 12-TET frets (never overlapping the previous fret). Both views redraw.
- **String count** keeps existing open frequencies; extra strings take the next default (A/D/A/D cycle).
- **Spacer edit** slides this fret and all later frets. Commit on `change` (Enter/blur), not on every keystroke.
- **Height inputs** live on `.side-view` so they scroll with the SVG; leftover labels are removed on redraw.

---

## Enhancement ideas (not committed)

- Instrument presets: guitar 650 mm / 22 frets / EADGBE (intonation sets are already in the Configuration menu).
- Show **interval** between two clicked notes (ratio + cents).
- Optional inharmonicity / pressed-string stretch.
- Persist last session in `localStorage`.
- Split CSS/JS out of `index.html` only if we start testing; for GitHub Pages the single file is convenient.

---

## How to run locally

Open `index.html` in a browser, or from the site root:

```bash
# from saraswativeena.github.io
python3 -m http.server 8080
# then visit http://localhost:8080/veena-fret-position/
```

No dependencies, no bundler.
