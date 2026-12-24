# Kessler Shield

A browser-native 3D orbital conjunction screening and Near-Earth Object (NEO) risk engine. Decouples offline Python astrodynamics (`SGP4`, `KDTree`, Monte Carlo collision probability, Random Forest surrogate) from a lightweight WebGL frontend running at ~60 FPS on the client GPU.

**Live Dashboard:** https://kessler-shield-sigma.vercel.app/

<p align="center">
  <img src="assets/stage3_earth.png" width="800" alt="Kessler Shield Stage 03 Earth WebGL view showing rim-lit globe, orbital particle ribbon, and conjunction arcs" />
  <br />
  <sub><b>Figure 1.</b> Stage 03 Earth view rendering 517 tracked LEO objects (CelesTrak OMM GP) and active close-approach arcs directly in Three.js/GLSL.</sub>
</p>

---

## System Architecture

```text
CelesTrak OMM (GP JSON) + NASA JPL NeoWs
        │
        ▼  Offline Astrodynamics & ML Pipeline (Python)
SGP4 (97 epochs, 24h) ─► 3D KDTree (<50 km) ─► Monte Carlo Pc (5,000 trials) ─► Random Forest Surrogate
        │
        ▼  Static Data Contract (~221 KB)
kessler_live.json  +  index.html (Three.js / GLSL WebGL Engine)
        │
        ▼
Vercel Static Edge (0% Cloud GPU · Client-Side Rendering)
```

<p align="center">
  <img src="assets/stage2_earth.png" width="800" alt="Kessler Shield Stage 02 orbital distribution view transitioning toward Earth" />
  <br />
  <sub><b>Figure 2.</b> Stage 02 orbital view showing the particle distribution and transition toward the Earth frame.</sub>
</p>

## Snapshot Metrics
* **Tracked LEO Objects:** 517 (`stations`, `starlink`, `cosmos-2251-debris`)
* **Screened Conjunctions (under 50 km):** 94 deduplicated pairs (20 `HIGH`-risk alerts)
* **Near-Earth Asteroids:** 15 tracked NASA JPL NeoWs objects
* **Total Static Payload:** ~323 KB (`index.html` + `kessler_live.json`)

## Technical Design
* **Spatial Indexing (DSA):** Replaces $O(N^2)$ brute-force pair checks with `scipy.spatial.KDTree` ($O(N \log N)$), followed by miss-distance sorting and `(id_a, id_b)` Time of Closest Approach (TCA) deduplication.
* **Uncertainty & Surrogate ML:** Computes 3D Gaussian collision probability ($\sigma = 1.5\text{ km}$, $R_c = 0.5\text{ km}$) over 5,000 Monte Carlo trials and fits a `RandomForestClassifier` surrogate so browser-side avoidance-maneuver sliders respond immediately.
* **Decoupled Frontend/Data Contract:** The visual engine (`index.html`) stays frozen while telemetry (`kessler_live.json`) updates independently without UI regressions.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/stage4_target_lock.png" width="390" alt="Stage 04 target lock dossier showing close-approach TCA profile" /><br />
      <sub><b>(a) Conjunction Lock &amp; TCA Profile.</b> Screened 3D KDTree pair with miss-distance trajectory and target dossier.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/risk_lab.png" width="390" alt="Risk Lab avoidance maneuver simulator showing collision probability drop" /><br />
      <sub><b>(b) Surrogate Maneuver Lab.</b> Interactive avoidance delta-v simulation powered by the Random Forest surrogate.</sub>
    </td>
  </tr>
</table>

## Running Locally

```bash
git clone [https://github.com/tanishqkumar7717-gif/kessler-shield.git](https://github.com/tanishqkumar7717-gif/kessler-shield.git)
cd kessler-shield
python -m http.server 8000
# Open http://localhost:8000
```

## Limitations & Roadmap
* Position uncertainty currently uses an isotropic $\sigma = 1.5\text{ km}$ sphere for rapid prototyping.
* **Next (`v1.1`):** Automated 6-hour telemetry refresh via GitHub Actions (`build_data.py`), sub-minute TCA root finding, and anisotropic Radial–In-Track–Cross-Track (RTN) covariance ellipsoids.

## Disclaimer & Attribution
Undergraduate research and visualization prototype—**not** an operational space-traffic warning system.
* Orbital GP data: **CelesTrak** (`celestrak.org`)
* Asteroid telemetry & planetary imagery: **NASA / JPL** (public domain; no endorsement implied)
* 3D rendering: **Three.js** (MIT License)
* Code licensed under the **MIT License** — see [`LICENSE`](LICENSE).
