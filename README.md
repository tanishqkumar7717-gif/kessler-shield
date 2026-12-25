# Kessler Shield

A 3D orbital debris and Near-Earth Object (NEO) risk dashboard that runs in your browser without a backend server.

Live demo: https://kessler-shield-sigma.vercel.app/

<p align="center">
  <img src="assets/stage3_earth.png" width="800" alt="Kessler Shield live Stage 03 Earth view with orbital particles and close-approach arcs" />
  <br />
  <sub>Real viewport capture straight from the live build. No AI-generated banners, no fake UI mockups. If you click the link above, this is what actually loads.</sub>
</p>

---

## Why I Built This (and Why My GitHub Is a Lab)

I'm a 2nd-year B.Sc. AI & Cybersecurity student at IIT Patna (Class of 2028). I don't want my GitHub to look like a trophy shelf or a collection of copied tutorial clones. I'm treating it as a **lab notebook**.

I watch a lot of research repos from places like MIT, Princeton, and Chinese open-source AI labs. Not because I'm trying to sprint at their exact pace or copy their resume checklist — I have my own pace, my own curiosity, and different idols — but because their discipline is worth borrowing: show real outputs, write down what actually broke, don't fake metrics, and keep the math clear enough that somebody else can verify it.

I picked space debris because it forced together almost everything I wanted to actually *use* instead of just reading slides about: real public APIs, orbital propagation math, spatial DSA (`KDTree`), Monte Carlo simulation, machine learning as an engineering shortcut, and 3D graphics.

---

## What This Project Actually Does (Plain-English Version)

Up in Low Earth Orbit (LEO), thousands of satellites and chunks of old broken satellites are whipping around Earth at insane speeds. When two pass close to each other, that's called a **conjunction**.

If you want to know whether two objects might collide, you run into three practical problems:

1. **Where will everything be tomorrow?** Raw satellite data doesn't come as a neat movie. You take orbital descriptions (from CelesTrak) and run physics math (`SGP4`) to predict each object's position at future timestamps.
2. **Who passes too close to whom?** Checking every satellite against every other satellite one by one scales badly ($O(N^2)$). A 3D `KDTree` lets you ask *"who is within 50 km of this object?"* in $O(N \log N)$ instead.
3. **What's the actual risk if both measurements are slightly fuzzy?** Satellite positions aren't infinitely exact, so you don't just check if two dots touch. You nudge the positions slightly thousands of times with random Gaussian noise (Monte Carlo) and count how often they get closer than a safety radius.

**The catch:** running 5,000 random trials live inside a web browser every time you drag a slider would make your laptop fan sound like a rocket launch. So I trained a lightweight `RandomForestClassifier` **surrogate** offline on the Monte Carlo outputs. Now dragging the avoidance maneuver slider in the browser gives an instant estimate without melting the tab.

---

## How I Got Here (Learning Path to This Build)

This didn't start with 3D orbits and GLSL shaders. It stacked up piece by piece over 2026:

* **Stage 1 — Basic Python & tabular ML (`Exoplanet Hunter`):** Got comfortable with Jupyter Notebooks, cleaning messy datasets, `scikit-learn` train/test splits, and realizing most beginner ML is actually data formatting.
* **Stage 2 — Real competitions & ensembling (Matsuo Lab GCI program, Univ. of Tokyo):** Worked on the Home Credit dataset in Google Colab (`114` engineered features, 5-fold ensemble of LightGBM GBDT, LightGBM ExtraTrees, and XGBoost Hist, scoring `0.76464`). That taught me how real validation works and cured me of trusting a single default model.
* **Stage 3 — Putting ML inside an actual system (`Kessler Shield`):** Here is where ML finally clicked for me beyond fitting notebooks for a leaderboard score. I wouldn't pretend I've "mastered" machine learning — I'm a 2nd-year student, there is still a mountain left — but this is the first project where I generated my own physics data, turned a slow simulation into a fast ML surrogate, and shipped the result inside software anyone can open with a link.

---

## How I Divided the Work & Operated

My biggest rule on this build was **don't let the pretty 3D UI and the Python math tangle together**. If you change an orbital parameter, you shouldn't accidentally break camera zooming. So I split the whole project into two decoupled halves:

* **Kitchen (offline Python in Google Colab):** Fetches real feeds, runs `SGP4`, `KDTree`, Monte Carlo, and trains the Random Forest. Exports one compact static JSON file: `kessler_live.json` (~221 KB).
* **Dining room (frozen frontend in `index.html`):** Reads `kessler_live.json` and renders everything in Three.js + GLSL right on the visitor's own GPU.

```mermaid
flowchart LR
    A["CelesTrak OMM + NASA NeoWs"] --> B["Python in Colab<br/>SGP4 · 97 epochs / 24h"]
    B --> C["3D KDTree<br/>under 50 km filter"]
    C --> D["Monte Carlo Pc<br/>5,000 trials"]
    D --> E["Random Forest<br/>surrogate"]
    E --> F["kessler_live.json<br/>~221 KB static file"]
    F --> G["index.html<br/>Three.js + GLSL"]
    G --> H["Visitor's GPU<br/>Vercel static host"]
```

Paying for cloud GPUs on a student budget wasn't happening, so keeping compute offline and pushing rendering to the browser solved two problems at once: ~323 KB total site payload, free static hosting on Vercel, and ~60 FPS on normal laptops.

**Workflow & small decisions I learned the hard way:**
* **Ditching `OrbitControls`:** Three.js's default camera helper fought my custom 4-stage zoom timeline (`01 Vortex` → `02 Burst` → `03 Earth` → `04 Zoom`) and got stuck zooming back from Stage 3 to Stage 2. Ripping it out for a continuous `masterZ` (`0.0` to `2.0`) variable and a small damped spherical drag controller took less patience than fighting someone else's camera defaults.
* **No API keys in browser JS:** Early on, fetching NASA directly from the frontend sounds simpler until you realize you'd leak your API key in View Source and hit CORS/rate-limit errors (`403`/`429`). Keeping API calls offline in Colab avoided all of that.
* **Switching off manual drops:** First deployment was a manual Vercel Drop (Dec 20). Linking GitHub `main` straight to Vercel meant pushing `kessler_live.json` or `README.md` updates the live site automatically.
* **Keeping root clean:** Only `index.html`, `kessler_live.json`, `README.md`, `LICENSE`, `.gitignore`, and an `assets/` folder for real captures.

---

## Tech & Skills Used (and Why)

| Piece | What It Does Here | Why I Picked It Instead of Something Else |
| :--- | :--- | :--- |
| **CelesTrak OMM + NASA NeoWs** | Live GP satellite data (`stations`, `starlink`, `cosmos-2251-debris`) + Near-Earth Asteroids | Public, free, actual orbital parameters (`517` LEO objects, `15` NEOs in this snapshot) |
| **`sgp4` (Python)** | Propagates satellites 24 hours ahead (`97` epochs, 15-min steps) | Standard lightweight orbital propagator without building a full N-body integrator |
| **`scipy.spatial.KDTree`** | Finds pairs passing under `50 km` → `94` deduplicated conjunctions (`20` `HIGH`-risk) | Textbook DSA paying off in real life: $O(N \log N)$ beats brute-force $O(N^2)$ immediately |
| **Monte Carlo (`numpy`)** | `5,000` 3D Gaussian trials per pair ($\sigma = 1.5\text{ km}$, $R_c = 0.5\text{ km}$) | Easy to read, verify, and reason about than deriving closed-form covariance integrals on day one |
| **`RandomForestClassifier` (`scikit-learn`)** | Learns the Monte Carlo risk boundary (~99.5% accuracy on my simulated labels) | Fast, interpretable tabular model that lets the browser maneuver slider feel instant |
| **`Three.js` (`0.170.0`) + GLSL** | Renders particles, rim-lit Earth, conjunction arcs, and custom cursors | Runs natively in any browser via WebGL; zero server GPU bills |
| **GitHub + Vercel CI/CD** | Stores repo, serves static assets, auto-deploys `main` | Simple feedback loop while learning real Git hygiene |

*(Quick honesty check on that ~99.5% figure: getting 99.5% on synthetic labels generated by my own simulator does not mean I solved space traffic safety. It just means the Random Forest faithfully learned the decision boundary of my Monte Carlo loop fast enough for live UI sliders.)*

---

## Visual Walkthrough (Real Captures Only)

<p align="center">
  <img src="assets/stage2_earth.png" width="800" alt="Kessler Shield orbital particle distribution view" />
  <br />
  <sub><b>Stage 02 transition.</b> Moving from the opening view into the orbital particle distribution around Earth.</sub>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/stage4_target_lock.png" width="390" alt="Stage 04 target lock dossier showing close-approach TCA profile" /><br />
      <sub><b>Stage 04 — Target Lock.</b> Clicking a screened pair locks the reticle and opens the TCA close-approach dossier.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/risk_lab.png" width="390" alt="Risk Lab interactive maneuver simulator panel" /><br />
      <sub><b>Risk Lab.</b> Interactive avoidance maneuver slider estimating collision-probability drop via the Random Forest surrogate.</sub>
    </td>
  </tr>
</table>

---

## Note to Future Me: Where I Actually Am in Dec 2026

Writing this down honestly so when I open this repo in 2028 I can measure real progress (not highlight-reel progress):

* **Comfortable building right now:** Python data/ML scripts in Colab, `scikit-learn` / LightGBM / XGBoost workflows, basic spatial indexing (`KDTree`), static JSON contracts, deploying small web tools with GitHub → Vercel, and gluing frontend visuals together with Three.js + GLSL.
* **Can get working with docs & iteration:** Custom camera math without library helpers, reading astrodynamics specs (`SGP4` / OMM GP), debugging WebGL UI state machines.
* **Still weak / haven't shipped yet:** Proper local Git CLI workflows (branching, diffs, PRs instead of web uploads), GitHub Actions automated `cron` pipelines, secret management in CI, deeper astrodynamics covariance modeling, and keeping a project cleanly tested as it grows.

*(If you're reading this in 2028 and still pushing commits through the GitHub browser UI, go learn `git rebase` right now.)*

---

## Limitations & What This Is NOT

* **Prototype, not operational safety software.** Do not park a satellite or write a space-traffic report off this.
* **Isotropic uncertainty shortcut:** Position error currently uses a simple $\sigma = 1.5\text{ km}$ sphere. Real operational screening uses anisotropic RTN (Radial, In-Track, Cross-Track) covariance ellipsoids because satellites drift way more along their velocity vector than sideways.
* **Static snapshot:** `kessler_live.json` is currently updated from Colab rather than on an automatic live server schedule.
* **15-minute propagation steps:** Very fast close approaches can slip between coarse 15-minute samples without sub-minute root finding.

---

## Run It Locally

```bash
git clone [https://github.com/tanishqkumar7717-gif/kessler-shield.git](https://github.com/tanishqkumar7717-gif/kessler-shield.git)
cd kessler-shield
python -m http.server 8000
# Open http://localhost:8000
```

No `npm install`, no build step, no API keys needed just to explore the visualization.

---

## Next Up in the Lab (`v1.1` & Future Projects)

* **Automation & Git workflows:** Move the Colab script to `build_data.py` with GitHub Actions (`cron` every 6 hours) and Actions Secrets (`NASA_API_KEY`) — parked as a hands-on Git/CI learning project.
* **Better physics:** Coarse `<200 km` pass followed by 1-second `SGP4` TCA refinement, anisotropic RTN covariance (`~3.0 km` in-track vs `~0.5 km` radial/cross-track), and filtering stale (`>7 day`) or decaying (`<120 km`) epochs.
* **Better ML calibration:** Cost-sensitive probability thresholds so `HIGH`-risk recall stays above `0.99` instead of optimizing plain accuracy.

---

## Attribution & License

* Orbital GP data: **CelesTrak** (`celestrak.org`)
* Asteroid feeds & planetary imagery: **NASA / JPL** (public domain; no endorsement implied)
* 3D rendering: **Three.js** (MIT License)
* Code in this repo: **MIT License** — see [`LICENSE`](LICENSE).
