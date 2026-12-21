# lnkxr-website

Official website of **LNKXR** – *Validation without LOCK-IN.*

Live: **https://lnkxr.com** · Hosting: GitHub Pages (branch `main`, root) · Contact: hello@lnkxr.com

LNKXR is building a vendor-neutral validation platform for power electronics and embedded systems.
Validation intent is defined once and executed on **SIL, CHIL, HIL and lab hardware** through adapters,
either **on-site** at the customer or **hosted by LNKXR as Hardware-as-a-Service (HaaS)**.

---

## Repository structure

| File | Purpose |
|---|---|
| `index.html` | The whole site: markup, CSS and the small demo script, in one file |
| `lnkxr-logo.png` | Wordmark (white LNKXR, purple X, claim) |
| `impressum.html` | Legal notice (Impressum) |
| `datenschutz.html` | Privacy notice |
| `CNAME` | Custom domain `lnkxr.com` – **do not delete** |
| `CLAUDE.md` | Project rules and context for Claude Code |
| `CHANGELOG.md` | Version history and decisions |
| `designs/` | Archive of final designs: renders + standalone component pages ([overview](designs/README.md)) |
| `media/` | Published media: `haas-rack-film.mp4` (rack concept film, 720×1280, H.264, no audio) and its poster |
| `_config.yml` | Keeps docs and design archive out of the published site |

No build step, no framework, no dependencies. Edit `index.html`, commit, push – GitHub Pages deploys automatically.

## Page sections

| # | Section | Anchor | Notes |
|---|---|---|---|
| 1 | Hero | `#top` | Logo with teaser animation (`.hx`: two business cases V2X and SST around the LNKXR test lab node, phases G2V · V2G · SST) and a two-row flow (`.nf`: V2X standards → pre-compliance → certification body → grid connection; SST control/DC-DC/800 V DC/protection → LNKXR validation → partner MV lab → field release), "Charging electronics meets the grid. We test both.", V2G/GRID/800 V/HIL tags, grid + scanline |
| 2 | Problem | `#vision` | "Charging electronics and the grid speak different languages." |
| 2b | What we test | `#offer` | "Pre-compliance, before certification." Two business cases V2X and SST, path chips + 4 cards in 2×2 (grid connection, 800 V charging electronics, SST validation, remote regression), "Test lab in preparation" |
| 3 | Let engineering flow | `#flow` | **Animated architecture** (see below), tech cards, terminal |
| 3b | LNKXR HaaS NODE | `#node` | **Demonstrator hardware, under development** (see below) |
| 4 | Hardware-as-a-Service | `#haas` | **HaaS console demo** (see below) |
| 4b | LNKXR Sequencer | `#sequencer` | **Sequencer run demo** (see below) |
| 5 | Platform | `#platform` | Knowledge · Validation · Connect |
| 6 | LNKXR AI | `#ai` | Extract → Structure → Validate |
| 7 | Why LNKXR | – | "Your validation knowledge should outlive your toolchain." |
| 8 | Status | `#status` | Currently in development |
| 9 | Contact | `#contact` | `mailto:hello@lnkxr.com` |

## Components

### Architecture flow (`#flow`, CSS scoped to `.arch`)
Inline SVG, no JavaScript.

```
01 KNOWLEDGE        02 LNKXR CORE              03 EXECUTION                 04 EVIDENCE
Requirements   ──▶  LNKXR AI · Extract    ──▶  SIL      (terminal icon)  ──▶  Results
Schematics          Knowledge model            CHIL     (controller board)    Traceability
Manuals             Validation intent          HIL      (rack, LEDs)          Report
                    ▲ On-prem AI compute       LAB / HW (supply + waveform)
                                               Deployment: ON-SITE | HOSTED · HaaS
```

- Pulses run along the wires with SVG `<animateMotion>`; rack LEDs, waveform and the deployment tiles use CSS keyframes.
- Four KPI tiles below: Validation intent · Execution · Deployment · Status.
- Mobile: the diagram scrolls horizontally ("Swipe to explore →").

### HaaS NODE (`#node`, CSS scoped to `#node`)
Promotes the first **HaaS NODE demonstrator** (compact 19" unit) as *under development*.
Built natively in HTML/CSS from the public promo slide `03_HaaS_NODE_website_promo_PUBLIC.png`
(source: private `mvpzer0` repo, `HaaS_demonstrator/`).

- Device render with blinking RUN/LINK LEDs, status display "NODE 01 · BRING-UP · IN BUILD", glow line.
- Public function blocks only: control plane, FPGA acceleration, automotive bus, switchable DUT power,
  one uplink per node, REST · MQTT · Web UI, single node to full rack, lock-in: none.
- **"From demonstrator to HIL rack"** scene (inline SVG, CSS keyframes, 10 s loop): the node lifts off a workbench
  ("Today · Demonstrator"), travels along a dashed trail and slides into the node slot of the first demonstrator HIL rack
  ("Next · HIL rack"). The rack shows network uplink, **one** HaaS NODE slot, I/O · fault injection,
  source · load (display 800.2 V) and a **DUT drawer** that opens to reveal the DUT (OBC). With
  `prefers-reduced-motion` the node is shown in the rack, without motion.
- **"Inside the HIL rack" film** (`.film`, between the journey scene and build progress): 48 s vertical concept
  animation `media/haas-rack-film.mp4` (720×1280, H.264, ~4.5 MB, no audio) with poster `media/haas-rack-film-poster.jpg`.
  Story: the node → replaceable function blocks → flow → node slides into the HIL rack (HV source, electronic load,
  network, DUT drawer) → DUT drawer opens: open 11 kW OBC, control unit wired to the node → end card.
  Labelled **"Concept animation · Vision · Rack in planning"**. Self-hosted, no external player.
  `<video muted loop playsinline controls preload="none">`; ~5 lines of JS play it only while it is in view
  and never autoplay with `prefers-reduced-motion`. Layout: two columns, stacked below 900 px.
  The animation source is kept in the private `mvpzer0` repo (`HaaS_demonstrator/animation/`); the public cut has no rack-height details.
- Build progress: Architecture ✓ · Demonstrator build (in progress) · Bring-up · First remote session.
- **Disclosure rule:** never publish component names, channel counts, storage size, connector types,
  network topology or VLAN schemes. Only function blocks, flow and API types.

### HaaS console (`#haas`, CSS scoped to `#haas`)
A **concept preview with simulated data** of how a customer monitors and controls a hosted HIL bench.
Example DUT: **on-board charger (OBC), 11 kW, 800 V**.

| Panel | Content |
|---|---|
| Top bar | Bench HIL-02 · DUT · hosted location · session clock · **E-STOP** |
| Power path | Grid 3~ → PFC (SiC) → DC link 850 V → CLLC (isolated) → emulated HV battery, each with an animated circuit symbol |
| DUT state | State machine, AC/HV contactors, control pilot (26.7 % / 16 A), insulation monitor |
| Live values | P_out, V_out, I_out, efficiency, T_max + 60 s trend |
| Bench control | Power limit 1–11 kW, battery emulator 550–920 V |
| Fault injection | Grid sag −15 %, phase loss L3, coolant +20 °C, CAN timeout |
| AC phase currents / thermal | Live 3-phase waveform, PFC/DC-DC SiC and transformer temperatures |
| Test sequence | `OBC-PWR-012`: insulation check → precharge → CP handshake → ramp → hold → grid sag ride-through → safe shutdown |
| Event log | Timestamped, traceable events |

- ~100 lines of inline vanilla JS (10 Hz simulation), no libraries, no network requests.
- Values are physically plausible (≈16.6 A per phase and ≈13.8 A DC at 11 kW / 800 V, η ≈ 95–96 %).
- Labelled **"Concept preview · simulated data · hosted benches in development"** – keep it that way.
- `prefers-reduced-motion` stops all decorative animation.

### Sequencer (`#sequencer`, CSS scoped to `#sequencer`)
Run demo of the hardware-neutral test sequencer from MVPzer0, labelled **"Concept preview · simulated data"**.
It replays the real example sequence `power_up_smoke.json` (5 steps: `set_output`, `wait`, `measure`,
`assert_range`, `assert_equal`) with the runner's behaviour: live status per step, stop at the first
failure, following steps SKIP.

| Element | Content |
|---|---|
| Top bar | Targets: Simulator (active) · HaaS NODE in development · HIL rack planned |
| Controls | RUN · PAUSE/RESUME · STOP · "Inject fault" (DC bus 53.1 V → PWR-004 FAIL) |
| Steps table | ID, step, action, detail, status, time (scrolls horizontally on mobile) |
| Side panel | PASS/FAIL/SKIP counters, DC bus gauge with 45–52 V band, output state, event log |
| Below | Three cards: plain JSON sequences · adapter interface · traceable evidence |

- ~40 lines of inline vanilla JS, no libraries, no network requests.
- Claim matches MVPzer0 reality: sequencer core with **simulator adapter only**; hardware adapters in development.

## Design system

| Token | Value |
|---|---|
| `--bg` | `#030305` |
| `--surface` / `--surface2` | `#08080D` / `#0C0B12` |
| `--text` / `--muted` | `#F5F5F7` / `#8D8D9C` |
| `--line` | `#20202B` |
| `--purple` / `--purple2` / `--purple3` | `#9D22FF` / `#C04CFF` / `#5F0AA8` |
| Status (HaaS only) | ok `#5FE3A1` · warn `#FFB547` · bad `#FF4D6D` |

Font: `Inter, ui-sans-serif, system-ui, …` (no external font loading). Max width 1180px.
Purple is an accent for signal and connection, not a fill colour.

## Content rules

- English copy, short sentences, technically credible. No hype words, no fake customers, team or testimonials.
- Offering focus: **SIL · CHIL · HIL · LAB/HW**. Pure simulation is not an offered execution target.
- Deployment: **on-site** or **hosted (HaaS)**.
- Anything not yet built is described as vision / in development.
- No tracking, no cookies, no external embeds.

## Editing and deploying

```bash
git checkout -b feature/my-change
# edit index.html
git commit -am "Describe the change"
git push -u origin feature/my-change   # open a pull request, merge to main
```

GitHub Pages publishes `main` within a minute or two. If the old version still shows, hard-refresh (Cmd + Shift + R).
