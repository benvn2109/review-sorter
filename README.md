# AI Customer Review Classifier

**Automatically sorting clothing reviews by topic, sentiment, fit and urgency with an LLM workflow in n8n, then benchmarking a local model against a cloud API.**

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71)
![Python](https://img.shields.io/badge/Python-pandas-3776AB)
![LLM](https://img.shields.io/badge/LLM-Claude%20Haiku%205.5%20%7C%20Llama%203.1-6B4FBB)

---

## Why this project

Online retailers get thousands of free-text reviews that nobody has time to read. The useful signal is buried in them: *"runs two sizes small"*, *"the colour is nothing like the photo"*, *"seam ripped on first wear, returning it"*.

This project builds a pipeline that reads each review and turns it into structured data that a product team, a customer-care team and a dashboard can use:

| Field | Values | Used for |
|---|---|---|
| `primary_topic` | sizing_fit, fabric_quality, style_design, colour_vs_photo, comfort, price_value, defect_damage, general_praise, other | What customers talk about |
| `secondary_topics` | Up to 2 from the same list | Reviews that raise several issues |
| `sentiment` | positive, negative, mixed, neutral | Compared with the star rating to find hidden problems |
| `fit` | runs_small, runs_large, true_to_size, not_mentioned | Size-guide fixes per product |
| `return_intent` | true / false | Why items get returned |
| `urgency` | high, medium, low | Customer-care queue |
| `confidence` | 0–1 | Flags reviews a human should check |
| `summary` | 15 words or fewer | Quick reading in the dashboard |

It also answers a practical question: **is a free local model good enough, or is a paid API worth it?**

---

## Pipeline

```mermaid
flowchart LR
    A[review.csv<br/>23,486 reviews] --> B[n8n workflow]
    B --> C{LLM}
    C -->|API| D[Claude Haiku 5.5]
    C -->|local| E[Llama 3.1 8B<br/>via Ollama]
    D --> F[Google Sheets]
    E --> F
    F --> G[01 Clean<br/>Python]
    H[Hand labels] --> I[02 Evaluate<br/>Python]
    G --> I
    G --> J[03 Insights<br/>Python]
    J --> K[Power BI dashboard]
```

### n8n workflow (`n8n/Review_Sorter_v3.json`)

1. **Read** the CSV and give each review a permanent `review_id` (its original row number).
2. **Skip** reviews with no text.
3. **Sample** a fixed set of 200 reviews: 40 per star rating, in alternating order (1★, 2★, 3★, 4★, 5★, 1★…), so any batch is balanced.
4. **Skip** reviews already labelled successfully, by reading the results sheet first. Failed reviews are retried on the next run.
5. **Label** one review at a time: system prompt + review → LLM → **Structured Output Parser** (JSON schema with allowed values, Auto-Fix on).
6. **Apply business rules in code**, not in the model: a return always means high urgency, and a positive review without a return means low urgency.
7. **Save** each result to Google Sheets straight away, with `model`, `processed_at`, `status` and `error_message`, so a crash or rate limit never loses work.

### Design decisions

- **Save after every review.** Long runs can be stopped and restarted without relabelling anything.
- **A fixed, balanced sample.** Both models are tested on exactly the same 200 reviews, with plenty of negative ones.
- **Clear-cut rules enforced in code.** Urgency stays consistent even when the model slips.
- **Separate stages.** Cleaning (Python), labelling (n8n + LLM) and analysis (Python + Power BI) each use the tool best suited to the job. Any stage can be rerun without rerunning the others.
- **One prompt for both models.** The prompt was locked before the benchmark so the comparison is fair. The full prompt is in [`prompts/system_prompt.md`](prompts/system_prompt.md).

---

## Repository structure

```
review-sorter/
├── n8n/
│   └── Review_Sorter_v3.json      # n8n workflow (credentials and Sheet ID removed)
├── prompts/
│   └── system_prompt.md           # the classification prompt used for both models
├── notebooks/
│   ├── 01_clean.ipynb             # validate IDs, clean text and categories, add analysis columns
│   ├── 02_evaluate.ipynb          # compare models against hand labels  (in progress)
│   └── 03_insights.ipynb          # business findings, weighted to the real rating mix  (in progress)
├── data/
│   ├── raw/                       # review.csv (not committed, see Data below)
│   ├── labels/                    # model outputs exported from Google Sheets
│   └── clean/                     # cleaned outputs from notebook 01
├── outputs/                       # tables for Power BI, rating weights, failure logs
└── README.md
```

---

## Data

**[Women's E-Commerce Clothing Reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)** (Kaggle): 23,486 reviews with rating, age, department, class and recommendation flag.

| Data-quality finding | Handling |
|---|---|
| 845 reviews (3.6%) have no text | Skipped by the n8n workflow |
| 14 rows have no division, department or class | None in the sample; would be labelled "Unknown" |
| HTML codes in some reviews (`&#39;`, double-encoded `&amp;#39;`) | Decoded in notebook 01 |
| Division misspelled as "Initmates" | Corrected for display |
| Ratings are skewed: 56% 5★, 4% 1★ | The sample is balanced for testing, then **re-weighted** to the real mix for business insights |

The dataset is not included in this repository. Download it from Kaggle and save it as `data/raw/review.csv`.

---

## Results so far

### Claude Haiku 5.5: 200-review benchmark

| Metric | Result |
|---|---|
| Reviews labelled | 200 / 200 |
| Format failures | 0 |
| Median time per review | 4.6 s (16.8 min in total) |
| Cost | $0.07 for 200 reviews (~3.5¢ per 100) |

### Model comparison *(in progress)*

| Model | Topic accuracy | Fit accuracy | Return recall | Format failures | Time per review | Cost per 100 |
|---|---|---|---|---|---|---|
| Claude Haiku 5.5 (API) | TBD | TBD | TBD | 0 / 200 | 4.6 s | ~3.5¢ |
| Llama 3.1 8B (local, CPU) | TBD | TBD | TBD | TBD | TBD | Free |

Accuracy will be measured against 200 hand-labelled reviews in `02_evaluate.ipynb`.

### Early observations from prompt testing
- **Fit direction is the hardest field.** "I usually wear a medium but bought a small" (the item runs large) is easy to reverse. Adding explicit rules and an example fixed most cases.
- **Topic names shape model behaviour.** The model first used `colour_vs_photo` for any mention of colour. A rule clarifying that praising a colour is `style_design` fixed it.
- **Prompt and parser instructions must agree.** A prompt line asking for "raw JSON only" conflicted with n8n's parser, which expects the answer inside an `output` object. Every Claude reply failed until the two were aligned.

---

## How to run

### Requirements
- [n8n](https://n8n.io) (self-hosted in Docker)
- An Anthropic API key **or** [Ollama](https://ollama.com) with `llama3.1:8b`
- A Google Cloud service account with the Google Sheets API enabled
- Python 3.10+ with `pandas` and `numpy`

### Steps
1. **Data:** place `review.csv` in n8n's files folder (`/home/node/.n8n-files/`).
2. **Google Sheet:** create a spreadsheet with a tab named `haiku` (or `llama`), share it with your service account, and paste this header row into A1:
   ```
   review_id	clothing_id	age	division	department	class_name	rating	recommended	positive_feedback	review_text	primary_topic	secondary_topics	sentiment	fit	return_intent	urgency	confidence	summary	model	processed_at	status	error_message
   ```
3. **Import** `n8n/Review_Sorter_v3.json` into n8n. Follow the **Setup notes** on the canvas: add your own credentials, replace `YOUR_GOOGLE_SHEET_ID`, and connect the model you want to test.
4. **Run** with Batch Size 5–20 first, check the sheet, then run 200.
5. **Export** the tab as CSV to `data/labels/` and run the notebooks in order.

> **Never commit credentials.** API keys and the service-account JSON belong in n8n's credential store only.

---

## Limitations

- **Sample size.** 200 reviews are enough to compare models, but small groups (for example, under-30s or a single product class) have only a handful of reviews.
- **Balanced sample.** Raw percentages overstate complaints. Business figures use rating weights (see notebook 01).
- **Truncated text.** Some source reviews are cut off at about 500 characters, so the model sometimes sees an incomplete review.
- **One labeller.** Hand labels come from one person. A second labeller would allow inter-annotator agreement to be measured.

## Next steps

- [ ] Finish the Llama 3.1 benchmark run
- [ ] Hand-label the 200 reviews
- [ ] `02_evaluate.ipynb`: accuracy, confusion matrix, error analysis
- [ ] `03_insights.ipynb`: weighted business findings
- [ ] Power BI dashboard
- [ ] Optional: full-dataset run with the Batch API and prompt caching, stored in PostgreSQL

---

## Author

**Vu Nguyen** · Bachelor of Data Science, Deakin University
[LinkedIn](https://www.linkedin.com/in/benvunguyen) · [GitHub](https://github.com/benvn2109) · [Portfolio](https://www.datascienceportfol.io/benvn2109)
