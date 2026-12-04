# SDG Port Hub

**Interactive simulator of the SDG Attributes framework: a sustainability assessment for ports, with 84 indicators in 20 thematic dimensions aligned with SDGs 7, 8, 9, 11, 12, 13, 14 and 17 (*Marine Policy*, 2025)**

[![Paper DOI](https://img.shields.io/badge/Paper-10.1016%2Fj.marpol.2025.106841-blue)](https://doi.org/10.1016/j.marpol.2025.106841)
[![Software DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20708457.svg)](https://doi.org/10.5281/zenodo.20708457)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Live app](https://img.shields.io/badge/Live-SDG%20Port%20Hub-2ea44f)](https://sdg-port-hub-sable.vercel.app)

## What this is

The React/TypeScript application that implements the SDG Attributes framework of Cunha et al. (2025). You can browse every indicator and its scoring criteria, score a port on a 0–3 scale, and see the result by SDG (gauge, radar chart and progress bars). Scores can be exported as CSV or JSON, or printed.

Live app: [sdg-port-hub-sable.vercel.app](https://sdg-port-hub-sable.vercel.app)

The citable software record (licence, CITATION.cff, article metadata) lives in [atributosods](https://github.com/darlianecunha/atributosods). This repository is the application source. The public URL is [sdg-port-hub-sable.vercel.app](https://sdg-port-hub-sable.vercel.app).

The software DOI used here is the Zenodo **concept DOI** [10.5281/zenodo.20708457](https://doi.org/10.5281/zenodo.20708457), which always resolves to the latest version. The version DOI for the current archive (v0.1.0, 15 June 2026) is [10.5281/zenodo.20708458](https://doi.org/10.5281/zenodo.20708458). They are not two different records: the `atributosods` README badge pointed at the version DOI, while this repo's JSON-LD already used the concept DOI. For citations that should remain valid after a new release, use the concept DOI.

## How the model works

The indicator list and criteria are in `client/src/lib/sdgData.ts`, described there as based on Cunha et al. (2025), *Marine Policy* 181, 106841. Each of the 84 indicators is scored from 0 to 3. The maximum total is 252 (84 × 3). Unanswered indicators count as 0 in the running total and are left blank in the export.

| Score | Meaning in the UI colour scale (criteria text is specific to each indicator) |
|---|---|
| 0 | First level (red) |
| 1 | Second level (orange) |
| 2 | Third level (yellow) |
| 3 | Fourth level (green) |

TODO: the generic 0–3 labels ("no evidence" … "best practice") are written up in the `atributosods` README and the paper; they are not stated as a single table in this repo. Uncomment or copy them here if you want the same wording.

| SDG | Theme | Indicators | Max score |
|---|---|---:|---:|
| 7 | Affordable and Clean Energy | 14 | 42 |
| 8 | Decent Work and Economic Growth | 17 | 51 |
| 9 | Industry, Innovation and Infrastructure | 12 | 36 |
| 11 | Sustainable Cities and Communities | 7 | 21 |
| 12 | Responsible Consumption and Production | 8 | 24 |
| 13 | Climate Action | 8 | 24 |
| 14 | Life Below Water | 8 | 24 |
| 17 | Partnerships for the Goals | 10 | 30 |

Overall performance labels from `getPerformanceLabel()`: Excellent (≥ 80%), Good (≥ 60%), Moderate (≥ 40%), Incipient (≥ 20%), Critical (< 20%).

The app has two tabs: **Indicators Reference** and **Simulation Tool**. Scores live only in the session (`useState`); they are not written to `localStorage`.

## How to run

The app is a Vite + React SPA. `package.json` pins `pnpm@10.4.1` as the package manager. Node is not pinned; use a current LTS. TODO: add an `engines` field if you want a required Node version.

```bash
pnpm install
pnpm dev
```

Then open the URL Vite prints (the script uses `vite --host`). Other scripts: `pnpm build`, `pnpm preview`, `pnpm check` (TypeScript), `pnpm format`.

`server/` is a small Express static server for local production-like runs (`pnpm build && pnpm start`). It is not used on Vercel. Deploy follows [`DEPLOY.md`](DEPLOY.md): `vercel.json` sets `framework` to vite, `buildCommand` to `vite build`, `outputDirectory` to `dist/public`, and an SPA fallback to `index.html`.

## Limitations

- Scoring is entered by the user. The app does not load official port scores or claim a certified assessment of any named port.
- Unanswered indicators are treated as 0 in the on-screen total, which will understate a partly completed form; the CSV/JSON export leaves those scores blank.
- This repository is the front-end implementation of a published framework, not the journal article itself.

## How to cite

Please cite both the article and the software. Metadata in [`CITATION.cff`](CITATION.cff). The software DOI below is the concept DOI (always the latest version).

Cunha, D. R., Costa, M. D. C., Oliveira, C. B. M., & Pereira, N. N. (2025). SDG attributes: A sustainability assessment framework for Brazilian ports. *Marine Policy*, 181, 106841. https://doi.org/10.1016/j.marpol.2025.106841

Cunha, D., Oliveira, C. B. M., & Costa, M. D. C. (2026). *Atributos ODS* [Software]. Zenodo. https://doi.org/10.5281/zenodo.20708457

(The wording above is taken from `client/index.html`.)

## Licence

[MIT](LICENSE) © 2026 Darliane Ribeiro Cunha, as already declared in `package.json` (`"license": "MIT"`). `package.json` does not list copyright holders beyond that field; the authors named in the app's JSON-LD are Darliane Ribeiro Cunha, Clóvis Bôsco Mendonça Oliveira and Markus Dannyllo Carneiro Costa. TODO: confirm whether co-authors should be added to the copyright line.
