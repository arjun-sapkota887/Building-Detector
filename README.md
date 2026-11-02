<!--
  MCS 3950 project repository — template
  ======================================
  Replace everything in <angle brackets>. Delete these HTML comments as you go.
  Fill the top three sections in on day one; they take five minutes and they
  are what the instructor reads first.
-->

# Detecting Rural Building Loss in PEI Aerial Imagery

**Team:** Arjun Sapkota, Sohail Shrestha, Siddhartha Gautam
**Project option:** 8 — Building Identification
**Research question:** Using a classical and a deep learning method, which can count most reliably across five PEI sites?

---

## Status

<!-- Keep this current. Two lines. It is the first thing anyone reads. -->
Project Proposal finished. Make changes as per the feedback of the submitted proposal.

Last updated: <2026-10-09>

---

## How to run this

> This section is graded. A reader who has never seen your project should be
> able to reproduce your figures from it.

### What you need

```bash
# <python version, and how to install dependencies>
pip install -r requirements.txt
```

<Anything else: a GPU, a Colab runtime type, an API key — say so here.>

### What data it expects

<Which years, which tiles, and where the code expects to find them. Give the
exact folder layout, because "put the images in the data folder" is not
reproducible.>

```
data/
  1935/   <what goes here>
  1968/   <what goes here>
```

**The imagery is not in this repository** — see [Data](#data) below.

### The pipeline, end to end

<The actual sequence of commands or notebooks, in order. If a step takes 40
minutes, say so. If a step must be run twice, say so.>

```bash
python src/01_preprocess.py      # <what it does>
python src/02_segment.py         # <what it does>
```

### Which script produces which figure

<!-- Fill this in as you write the report, not the night before. -->

| Figure / table in the report | Produced by | Notes |
|---|---|---|
| Figure 1 — <caption> | `notebooks/<name>.ipynb` §<n> | |
| Figure 2 — <caption> | `src/<name>.py` | |
| Table 1 — <caption> | `src/<name>.py` | |

---

## Repository layout

```
data/           imagery — NOT committed, see below
notebooks/      exploration and figure generation
src/            the pipeline: code that runs start to finish
results/        small output artefacts (numbers, plots) that the report uses
docs/           proposal, progress report, final report
```

<Adjust this to match what you actually do. An accurate three-line layout beats
an aspirational ten-line one.>

---

## Data

The aerial imagery is **not committed to this repository** — it is large and its
redistribution is restricted. Commit code, configuration, and small result
artefacts only.

- **Source:** Building Identification dataset, provided via Google drive.

- **Access and availability:** The original imagery is not included in this repository because redistribution is restricted. To reproduce the analysis, download the Building Identification dataset ZIP file from the course and extract its contents into the 'data/' directory. 

**Expected directory structure:**

```text
data/
├── cardigan_farms/
│   ├── 1935.png
│   ├── 1968.png
│   ├── 2020_context.png
│   └── info.txt
├── pownal/
├── west_summerside/
├── oleary/
└── kensington/
```

- **To obtain it:** <how a teammate or the instructor gets the same files>
- **Preprocessing already applied:** <resampling, cropping, registration — be
  specific, because "cleaned up" is not reproducible>

---

## Milestones

| Milestone | Due | Done |
|---|---|---|
| Team formation & project ranking | Fri Sept 25 | [ ] |
| Project proposal (1 page) | Mon Oct 5 | [ ] |
| Progress report (2–3 pages + repo link) | Mon Nov 9 | [ ] |
| Poster session — Day 1 | Mon Dec 7 | [ ] |
| Poster session — Day 2 | Wed Dec 9 | [ ] |
| Final report (6–8 pp, IEEE format) | Wed Dec 16 | [ ] |
| Repository development history | Wed Dec 16 | [ ] |

---

## How this repository is graded

<!-- Leave this section in place. It is here so nobody can say they didn't know. -->

The repository is worth **10% of the project mark** and is graded on *how the
work developed*, not only on what it ends up containing. A repository whose
entire history is one commit made the night before the deadline scores poorly
no matter how good the final code is.

| Expectation | What it means |
|---|---|
| Sustained activity | Commits spread across the project period, not bunched at the end |
| Meaningful commit messages | `fix registration drift on 1958 tiles` — not `update`, `stuff`, `asdf` |
| Visible iteration | Things tried, failed, changed. Dead ends are expected — delete them in a later commit rather than hiding that they happened |
| All members contributing | Every member has commits under their own identity |
| Working state at milestones | It runs at the progress report checkpoint, or the README says plainly what does not |
| Reproducibility | The "How to run this" section above, filled in properly |

**Before your first commit:** set your Git identity, or your work will be
credited to somebody else.

```bash
git config user.name  "Your Name"
git config user.email "your@email.com"
```

If you pair-program, say so in the commit message (`co-authored with ...`) so
the history reflects what actually happened.

---

## Use of generative AI

AI use is permitted throughout this project, for code and for prose. **What is
required is disclosure.** Undisclosed use is academic dishonesty; disclosed use
is not.

Keep notes here as you go — Appendix A of the final report asks for this, and
reconstructing it in December from memory is miserable.

| Tool | Used for | Where it shows up |
|---|---|---|
| <e.g. Claude> | <e.g. drafting the tile-registration loop> | `src/02_register.py` |
