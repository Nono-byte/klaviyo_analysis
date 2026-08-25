# From Mailing List to Decisions

An end-to-end marketing analytics pipeline built on email marketing platform data, structured as ten
chapters that move from data validation through to a deployable lapse-propensity model.

The notebook is written as a consulting deliverable rather than an exploration scratchpad. Each chapter
answers a specific commercial question, states what the evidence supports, and — where the evidence
does not support a conclusion — says so explicitly.

---

## Contents

| File | Purpose |
|---|---|
| `klaviyo_analysis_interpreted.ipynb` | The analysis notebook, with written interpretation beneath each output |
| `generate_klaviyo_data.py` | Generator producing the four synthetic source tables |
| `profiles.csv` | Contact records: subscription status, acquisition source, purchase rollups |
| `campaigns.csv` | One-off sends with aggregate performance figures |
| `flows.csv` | Automated journeys with entry, completion and revenue figures |
| `events.csv` | The interaction stream — opens, clicks, purchases, subscribes |

Running the final cell writes seven output tables to an `outputs/` subfolder, timestamped, ready to
feed a reporting layer.

---

## Setup

### Google Colab

Upload the four source files to a folder in My Drive, then set the folder name in Chapter One:

```python
DRIVE_FOLDER = "Ecommerce-research"
```

The mount cell handles the rest. Folder names are case-sensitive and a rename made while Drive is
mounted will not be visible until the session restarts.

### Local Jupyter

The mount is skipped automatically and the notebook reads from its own folder. To point elsewhere:

```python
DATA_DIR = "/path/to/your/data/"
```

The trailing slash matters.

### Dependencies

`pandas`, `numpy`, `matplotlib`, `scikit-learn`. All present in Colab by default.

---

## Structure

| Chapter | Commercial question |
|---|---|
| 1 | What is in the data, and is it typed correctly? |
| 2 | Does the data support the numbers we intend to publish? |
| 3 | Is the audience growing, and is the growth worth having? |
| 4 | Which campaigns created value, and which merely created volume? |
| 5 | What are the automated journeys contributing unattended? |
| 6 | How much revenue is earned versus genuinely driven? |
| 7 | Who are the customers, in groups the business can act on? |
| 8 | Is acquisition quality improving or quietly degrading? |
| 9 | Which customers are about to lapse, and what do they take with them? |
| 10 | What belongs in front of the board? |

Each chapter maps to a module that would be lifted into a proper codebase once exploration is
finished.

---

## Findings from the current run

**Supported by the evidence**

- Automated journeys return **$24.11 per entry** against **$0.95 per recipient** on campaigns —
  roughly twenty-five times the revenue efficiency.
- A journey carrying **$83,855** of modelled revenue sits in draft status and has never been switched
  on.
- Roughly half of all journey entrants never complete. On the Welcome Series alone that drop-off is
  worth **$81,551**.
- The binding constraint on campaigns is the open, not the offer. More contacts are lost between
  delivered and opened than at every other stage combined.
- Value concentrates in a drifting segment: 221 high-value customers averaging 170 days since
  purchase, the single largest sized opportunity in the segmentation.

**Not supported by the evidence**

- Acquisition source quality, geographic concentration, cohort trajectory and lapse propensity all
  return no signal.
- Three headline measures are implausible on their face and must not be published: marketing-driven
  revenue at 100 per cent, paying customers at 99.9 per cent, repeat purchase rate at 98.1 per cent.
- A timestamp fault affects 94 per cent of profiles and compromises the cohort analysis directly.

---

## Known limitation: the source data needs richer behaviour

**This is the most important item in this README.** The analytical method holds throughout the
notebook. The current source data does not give it enough to find, and four chapters return no signal
as a direct consequence.

### What the generator currently does

Each contact is sampled independently for each campaign and each journey. Purchases are assigned at
random within those audiences. There is no persistent notion of a customer who behaves consistently
over time.

### What that produces

| Symptom | Observed | Realistic |
|---|---|---|
| Contacts who have purchased | 99.9% | 2–10% |
| Repeat purchase rate | 98.1% | 20–30% |
| Organic revenue share | 0% | 30–60% |
| Revenue per contact spread across sources | under 10% | 2–5× between best and worst |
| Revenue index across markets | 0.99–1.01 | 0.4–2.0 |
| Lapse model discrimination | 0.598 | 0.70+ where signal exists |

The last row is the one that matters most. A model cannot recover a pattern that was never encoded.
The 0.598 score is a property of the data, not a deficiency in the approach.

### What a second-generation generator needs

1. **Persistent customer propensity.** Assign each contact a latent engagement score at creation, then
   drive their opens, clicks and purchases from it. This single change creates the behavioural
   consistency that every predictive chapter depends on.

2. **A realistic purchase funnel.** Most contacts should never purchase. Of those who do, most should
   purchase once. A small minority should purchase repeatedly and account for a disproportionate share
   of revenue — which is what makes the concentration curve in Chapter Six meaningful.

3. **Organic transactions.** Purchases occurring with no preceding campaign or journey interaction.
   Without these, attribution is arithmetically forced to 100 per cent and Chapter Six cannot run.

4. **Differentiated acquisition sources.** Contacts from a checkout should convert materially better
   than contacts from a pop-up. This is the finding Chapter Three exists to surface and it is
   currently absent by construction.

5. **Geographic variation.** Different average order values and conversion rates by market, so the
   revenue index departs from 1.0.

6. **Genuine lapse dynamics.** Declining engagement should precede lapse — fewer opens, longer gaps,
   abandoned checkouts. This is the signal Chapter Nine is built to detect, and it needs to be written
   into the data deliberately.

7. **Time structure.** Seasonal peaks, a summer trough, campaign-driven spikes. The current monthly
   series swings between -28 and +20 per cent with no direction, which reads as noise because it is.

8. **Cohort drift.** Later cohorts should behave measurably differently from earlier ones, so the
   retention heatmap in Chapter Eight has something to reveal.

Points 1, 2, 3 and 6 are the priority. Together they would move four chapters from "no signal" to
producing defensible findings, without changing a line of the analysis.

---

## Productionising

1. Refactor each chapter into tested functions. Metric definitions in particular warrant unit tests —
   a formula validated once is safer than one reconstructed from memory each reporting cycle.
2. Schedule the Chapter Two validations as a job that fails loudly. Controls that execute only when an
   analyst opens a notebook are not controls.
3. Migrate the Chapter Ten definitions into the semantic layer of the reporting tool, so the dashboard
   and the board pack cannot diverge.
4. Operationalise the Chapter Nine model. Retrain on a schedule, monitor for feature drift, and write
   scores back to the marketing platform as a profile attribute, so a customer entering the high-risk
   band triggers a retention journey without human intervention.
5. Replace the placeholder uplift assumptions in Chapter Seven with measured holdout results.

---

## A note on the data

The source data is synthetic. Relationships within it are substantially artefacts of its generation,
and the notebook says so at both ends rather than presenting artefacts as findings. What is
demonstrated here is method and commercial reasoning.

Pointing the notebook at a live account requires changing `DATA_DIR` and confirming the column names.
Nothing else in the pipeline assumes synthetic input.
