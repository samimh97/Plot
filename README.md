# Spectra Lab

Plot, correct and fit XRD, Raman, PL and UV-Vis data in the browser, compared against a reference library of common oxides.

The whole app is one file, `index.html`. Download it and open it in a browser. Nothing is installed and no data leaves your computer. The plotting library is included in the file, so it also works offline.

## Tabs

| Tab | What it does |
|---|---|
| **XRD** | 2θ patterns with reference stick patterns, Cu Kα₂ stripping, peak fitting, crystallite size (Scherrer and Williamson–Hall) and lattice parameters |
| **Raman** | Spectra with reference Raman modes, baseline removal and peak fitting |
| **PL** | Spectra in wavelength or energy (with the Jacobian intensity correction), reference emission bands and peak fitting |
| **UV-Vis** | Absorbance, transmittance or reflectance spectra and band gaps from Tauc plots (see below) |

All tabs share smoothing, baseline correction, normalisation, figure styling and export.

## UV-Vis and band gaps

**Data.** Each file is marked as absorbance, transmittance or reflectance. The type is detected from the file when possible, and you can change it under *Data files*. Transmittance and reflectance can be fractions or percentages; percentages are recognised from the values.

**Plot as:**
- as measured
- absorbance: A = −log₁₀T for transmittance data
- Kubelka–Munk F(R) = (1−R)²/2R for diffuse reflectance (powders)
- absorption coefficient α = 2.303·A/d, using the film thickness you enter. This ignores reflection losses at the film surfaces.

The x axis can be wavelength (nm) or photon energy (eV), with E = 1239.84/λ.

**X- and y-range.**
- **X from / to** (under *UV-Vis data*) sets the range in the current unit. It limits the data used for the plot, the Tauc analysis and band fits. Switching between nm and eV converts it.
- **Y from / to** only changes what is shown, in the units plotted. Leave either box empty for an automatic limit. It is cleared when you change *Plot as*, because the units change.

**Tauc plot.** The *Tauc plot* view plots (Q·hν)^n against hν, where Q is α, A or F(R):

| Transition | n |
|---|---|
| direct allowed | 2 |
| indirect allowed | ½ |
| direct forbidden | ⅔ |
| indirect forbidden | ⅓ |

The band gap E_g is where the straight-line fit to the absorption edge meets the energy axis. You can set the transition for all spectra at once, or for each spectrum in the results table.

- **Automatic fit range:** *Find the linear region automatically* picks the steepest straight part of the edge for each spectrum and widens it while the fit stays linear (R² ≥ 0.99).
- **Manual fit range:** enter *Linear fit from / to* (eV) yourself.
- **Baseline correction (optional):** E_g is taken where the edge fit meets a line through the sub-gap region, not the zero line. This helps when there is absorption below the gap from defects or scattering.
- **Tauc plot axes (optional):** *Tauc plot x-axis from / to* (eV) and *y-axis from / to* change only what is shown, not the band gap. With an x-range set, the y axis rescales to the data in that range unless you set a y-range too.
- **Reference value:** a literature band gap for the selected material and phase is shown as a dotted line. Measured gaps shift with crystallite size, defects, doping and the analysis method, so treat it as a guide.

**Band fitting.** *Peak fitting* works on UV-Vis spectra too. Use it for absorption bands such as plasmon resonances, d–d and charge-transfer bands, or excitonic peaks.
- **What is fitted:** the spectrum as plotted (absorbance, F(R) or α).
- **Units:** bands are close to Gaussian in photon energy, so set the x axis to eV for band fitting. Switching between nm and eV converts the peak centres and fit range.
- **Results:** each band's centre in eV and nm, FWHM, height and area share.
- **Transmittance and reflectance:** plot these as absorbance or Kubelka–Munk first, because as measured they show bands as dips.

**Results.** The table gives E_g, the baseline-corrected E_g, the edge wavelength, the fit range and R². *Copy results* copies the table for pasting into a spreadsheet. *Download Tauc data (CSV)* saves the plotted points and fits.

## Files you can load

`.xy`, `.txt`, `.csv`, `.dat`, `.asc`, `.xrdml`, `.ras` and `.uxd`. You can load several files at once.

- **Separators:** columns can be separated by tabs, spaces, commas or semicolons.
- **Decimal commas:** files with decimal commas (`20,5⇥1000,25`) are read correctly.
- **Text encodings:** UTF-8, UTF-16 (Windows "Unicode text") and Windows-1252 files are all read.
- **Several y columns:** a file with more than one y column becomes one spectrum per column.
- **Binary formats** (Bruker `.raw`/`.brml`, Renishaw `.wdf`, `.spc`) and Excel workbooks can't be read. Export them as `.xy`, `.txt` or `.csv` from the instrument software or Excel first.

## Saving work

- **In the browser:** your files and settings are remembered when there is room. If there isn't, the app tells you.
- **As a file:** *Project › Save project* writes a `.json` file holding your spectra, settings and custom phases. You can open it on another computer.

## Figures and export

- **Journal styles:** ACS, Elsevier, RSC and Nature column widths (single and double column) and a slide size. With a journal style, sizes are in points at the printed size, and the plot on screen previews the exported figure. Check your journal's current author guidelines before you submit.
- **Text:** the font, plus separate sizes for the axis titles, tick labels, legend and annotations (peak labels and reference names).
- **Colours:** separate colours for all text, axis titles, tick labels, legend, annotations, and axis lines and ticks. Each one can be left on *auto*, which follows the text colour.
- **Images:**
  - PNG at 300, 600 or 1200 dpi. The resolution is stored in the file, so Word and layout programs place it at the right size.
  - SVG at the printed size in mm, which opens at the column width in Inkscape and Illustrator.
  - With *Custom size*, PNG and SVG export at the width and height you set in pixels.
- **Data:** the processed data export as CSV.

## Reference library

The library holds TiO₂ (anatase, rutile, brookite), ZnO, CeO₂, SnO₂, Fe₂O₃, Fe₃O₄, ZrO₂, Al₂O₃, SiO₂, NiO, CuO, Cu₂O, Co₃O₄, MgO, WO₃, MoO₃, In₂O₃, SrTiO₃, BaTiO₃, Si and carbon. You can add your own phases, which are saved in the browser and in project files.
