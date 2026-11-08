# MCS 3950 — Project Progress Report

**Due:** Mon Nov 9 EOD · **Length:** 2 pages, figures included · **Worth:** 10% of the project

This report is a checkpoint. It is graded in conjunction with your progress as evidenced by sustained and continual progress in your repository.

Copy this file into your repo's `docs/` folder, replace every `< >` placeholder, and delete the guidance in *italics* and the examples before you submit.

---

**Team:** <Name 1>, <Name 2>, <Name 3>
**Project option:** <e.g. Option 7 — Forest Composition: Deciduous vs. Coniferous>
**Image set / study site:** <e.g. forest set / Rustico woodlot>
**Repository:** <GitHub link>

---

## 1. Research question (≈ 3–4 sentences)

*Restate your question in one sentence, the years you are comparing, and what you will measure (an area in hectares, a count, a distance in metres, a match rank, …).*

*Say what has changed since the proposal and why. If the proposal feedback asked for something, say what you did about it.*

> Example: "How has the share of coniferous canopy in the Rustico woodlot changed between 1935 and 2020? We measure coniferous and deciduous area in hectares inside the forest mask for each year. We have dropped 1958, because the forestry ink outlines drawn on those prints confuse our texture features. Following the proposal feedback, we have chosen framing (b): train on 2020 colour, then measure how much accuracy drops when colour is removed."

## 2. What we have built so far (≈ ½ page)

*Walk through your pipeline step by step, in order, as it exists **today**. For each step, give one line: what it does, which method or OpenCV/library call you use, and whether it works yet.*

| Step | What it does | Method / tool | Status |
|---|---|---|---|
| 1 | <e.g. forest / non-forest mask> | <e.g. local mean + local std in a 21-px window, Otsu, open/close> | ✅ works on all years |
| 2 | <e.g. hand-label conifer / deciduous patches on 2020> | <e.g. 40 patches of 64 × 64 px, labelled from the colour image> | ✅ done |
| 3 | <e.g. classical conifer / deciduous split> | <e.g. Gaussian blur, then Canny edge density in a 21-px window; Otsu threshold inside the forest mask> | ⚠️ 81% on 2020 colour, 64% on 2020 greyscale |
| 4 | <e.g. deep-learning classifier> | <e.g. pretrained ResNet, fine-tuned on the 2020 patches (transfer learning, L14); boost our 40 labelled patches with augmentation: add a greyscale copy of each colour patch, so the model learns from texture and tone, not colour alone> | ❌ not started |
| 5 | <e.g. apply to 1935, 1968, 2000 and compare areas> | <e.g. per-year area table in hectares> | ❌ not started |

*Name your classical method(s) and your deep-learning method(s), and say where each one sits in the pipeline. If you have not started the deep-learning part yet, say so and say when you will.*

## 3. Results to date (≈ ½ page, including the figure)

*At least one figure showing an intermediate result from **your own site**, e.g. a mask laid over the photo, a before/after change map, matched features, a training curve. Give it a numbered caption that says what the reader is looking at and what to notice.*

> **Figure 1.** Example: "Conifer (red) / deciduous (blue) labels from our edge-density threshold over the 2020 image, shown in colour (left) and greyscale (right). Notice that the dense spruce stand in the north is labelled correctly in both, but the mixed stand in the south-east flips to 'deciduous' in greyscale." Produced by `notebooks/03_edge_density.ipynb`.

*Give the real numbers your code produced so far, even if they are rough. Say how you checked them: by eye against the photo, on a hand-labelled patch, against a known value. If you have no evaluation yet, say what you will compare against.*

> Example: "On 12 held-out 2020 patches, the edge-density threshold is 81% accurate with colour and 64% when we convert the same patches to greyscale. So far, 2020 has 112 ha of forest, of which 38% is labelled coniferous. We checked the forest mask by eye against the photo for all five years."

## 4. Problems and dead ends (≈ ⅓ page)

*Describe 2–3 real obstacles. For each one: what happened, what you think causes it, and what you tried or will try.*

*Something you tried that failed counts as progress. Say what you learned from it.*

> Example obstacles:
> - "Our forest mask counts dark green fields in 2020 as forest, because they have a similar tone. Using tone alone (no local standard deviation) made it worse, so texture is doing real work. Next we will try a larger window and a morphological opening to remove small false patches."
> - "The 1958 prints have hand-drawn stand outlines and letter codes in ink. Canny finds edges on the ink lines, so 1958 stands look like conifer. We dropped 1958 for now. We may come back and use the ink outlines as rough labels."
> - "We first tried an HSV hue threshold for conifer on 2020. It worked (about 85%), but it cannot be used on any other year, so it was a dead end for the historical comparison. We kept it as an upper bound."

## 5. Plan to the posters (≈ ⅓ page)

*From now to the poster sessions (Dec 7 and 9). What, who, by when. Include how you will evaluate your final result.*

| Task | Who | Done by |
|---|---|---|
| <e.g. label 40 more 2020 patches, half in mixed stands> | <Name> | <Nov 13> |
| <e.g. fine-tune a pretrained ResNet on greyscale patches (as in AL8); compare with the edge-density threshold> | <Name> | <Nov 23> |
| <e.g. apply the better model to 1935, 1968, 2000; area table per year> | <Name> | <Nov 27> |
| <e.g. check 10 patches per historical year by eye; write up accuracy and the colour → greyscale drop> | <Name> | <Dec 1> |
| Poster draft for the AL11 dry run | All | Dec 4 |

*If you are cutting something from the proposal, say what and why. Choosing to do less, well, is a good decision.*

> Example: "We are no longer trying to link changes to spruce budworm outbreaks. We don't have dates precise enough to test it, so the poster will just report the conifer share per year."

## 6. Who did what (≈ 3 lines)

*One line per team member. This should match the commit history in your repo.*

> Example:
> - **Sam:** forest mask notebook; the 1958 ink investigation
> - **Priya:** labelling notebook and the 2020 labelled patches
> - **Jordan:** edge-density notebook and the colour vs. greyscale comparison

## 7. Repository status (≈ 3 lines)

*Is the repo in a runnable state? Say plainly what runs and what does not. Name the notebook or script that makes Figure 1. Confirm the README says how to run it and that no imagery is committed.*

> Example: "`notebooks/01_forest_mask.ipynb` and `notebooks/03_edge_density.ipynb` run top to bottom in Colab. The second one makes Figure 1. `src/finetune.py` is a stub. The README lists the Drive folder the notebooks expect, and the images are in `.gitignore`."

---

## Before you submit — checklist

- [ ] 2 pages, with at least one figure from your own site
- [ ] Real numbers from your pipeline, not generic or estimated ones
- [ ] At least one honest obstacle or dead end described
- [ ] A plan with names and dates
- [ ] Repo link at the top; the repo runs, or says what doesn't
- [ ] The README is up to date including the AI Disclosure 
- [ ] Every team member has commits under their own Git identity
- [ ] All italic guidance, examples and `< >` placeholders deleted

## How it is marked

The progress report is marked on **evidence of meaningful progress** and an **honest assessment of challenges**. The repo you link is also checked at this milestone: steady commits from every member, clear commit messages, and code that runs (or clearly says what does not).

**Tip:** the final report needs an *Appendix A — Use of Generative AI*, including at least one time the AI output was wrong. Start keeping short notes now, while you still remember them.
