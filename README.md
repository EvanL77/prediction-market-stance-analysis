# Comment Stance and Prediction-Market Prices

COM495 Senior Seminar project by Evan Lyons.

Analysis code developed with AI coding assistance; research design, hand labeling and interpretation are my own.

**Question:** do Polymarket comment sections agree with the market price?

A local AI model (Gemma 4 12B) labels each comment YES, NO or NEUTRAL. The labels are checked against my own hand labels. Then the share of YES comments is compared with the market price over time in three resolved markets:

- TikTok ban before May 2025
- Fed rate cut at the September 2025 meeting
- Trump Bitcoin reserve within the first 100 days

It builds on my COM 328 project (market sentiment text classification) and on related work by Mbrice (stance detection in prediction-market comments), Pei et al. (StakeBench) and Deleep et al. ("How Wise Is The Crowd?").

## Method

![Method: Polymarket comments are hand labeled (627) and labeled by a local LLM (6,587), validated against each other, then compared with the market price week by week](images/method.png)

## Main results

| | TikTok ban | Fed Sept 2025 cut | Trump Bitcoin reserve |
|---|---|---|---|
| Comments labeled | 730 | 2,410 | 3,447 |
| Model accuracy vs hand labels (macro F1) | 0.701 | 0.710 | 0.678 |
| Comment YES share | 43% | 47% | 61% |
| Market price of YES (hourly average) | 28% | 84% | 23% |
| Weekly correlation, YES share vs price | 0.03 | 0.18 | 0.25 |

- In all three markets the comments lean toward the side the market thought was less likely.
- Stance changes do not clearly come before price changes.
- No clear herding after big price jumps (but only 1 or 2 jumps per market).

### Weekly comment YES share vs market price

Blue is the market's price of YES. Orange is the share of YES among comments that took a side, with the shaded band showing its uncertainty. Bars show comments per week.

**Fed rate cut, September 2025**

![Fed weekly comment YES share vs market price](images/fed_weekly.png)

**TikTok ban** (the last five weeks before the Jan 17, 2025 ruling)

![TikTok weekly comment YES share vs market price](images/tiktok_weekly.png)

**Trump Bitcoin reserve**

![Bitcoin reserve weekly comment YES share vs market price](images/btc_reserve_weekly.png)

The notebook has the full results and the secondary questions (lead/lag, divergence, convergence, herding).

## Run it

Everything is in one notebook: **`comment_stance_research.ipynb`**. It opens with results already in it, and it recomputes every number from the files in `data/`.

```bash
git clone <this repo>
cd <repo folder>
pip install -r requirements.txt
jupyter notebook comment_stance_research.ipynb
```

Then choose **Run All**.

- Takes about a minute.
- Needs no internet and no AI model.
- Section 9 checks the recomputed numbers against the reported results (36 of 36 match).
- Tables and charts are saved to `outputs/`.

Tested with Python 3.11, pandas 3.0, numpy 1.26, scipy 1.17, statsmodels 0.14, matplotlib 3.7.

## Re-running the AI labeling (optional)

Section 8 re-labels comments with the same model and settings. It is off by default. You need:

- [Ollama](https://ollama.com), started with `brew services start ollama` (Mac) or `ollama serve`
- the model: `ollama pull gemma4:12b` (about 7.7 GB; a machine with ~16 GB RAM)
- about 1 second per comment (the full Fed run is ~55 minutes)

Set `RUN_MODEL = True` in that cell. New labels go to `outputs/relabel_*.csv` and never overwrite `data/`. Stop Ollama afterwards with `brew services stop ollama`.

Locked settings: `gemma4:12b`, prompt v4 (`data/prompt/stance_prompt_v4.txt`, sha256 starts `7a6a41f1`), temperature 0, seed 42, context 4096, thinking off, one comment per request.

## Repository layout

| Path | Contents |
|---|---|
| `comment_stance_research.ipynb` | The whole method and every result. |
| `data/hand_labels/` | My hand labels: TikTok 177, Fed 230, Bitcoin reserve 220 comments. `source` says whether a row was picked at random or by keyword. |
| `data/model_labels/` | Gemma's label for every comment, with the comment and parent text. `*_test*` = the hand-labeled comments. `*_all_comments*` = every comment in the market window. `*_run_info.json` = model version and settings. |
| `data/prices/` | Hourly Polymarket price histories (JSON, unix time in UTC), plus TikTok's weekly last-trade prices. |
| `data/prompt/` | The exact prompt sent to the model. |
| `outputs/` | Tables (CSV) and charts (PNG) the notebook writes. |
| `images/` | Charts used in this README (from the final presentation). |

Label coding: YES / NO / NEUTRAL. On the labeling sheets 1 = YES, 2 = NO, 0 = NEUTRAL.

## Data sources

- **Comments:** public Polymarket comments from Polymarket's Gamma API (`/comments/keyset`).
- **Prices:** Polymarket's CLOB API (`prices-history`, hourly).
- **Privacy:** no user names, wallet addresses or profile IDs are stored. `@mentions` of other users inside comment text are replaced with `@user`. Names typed without an `@` may still appear in comment text.
- The comment text belongs to its authors and is shared here only for research reproducibility.

## Caveats

- **Associations, not causes.** Nothing here shows that comments move prices or that prices move comments.
- **Small sample.** Three markets, and short time series (Fed 8 weeks, Bitcoin reserve 26, TikTok 14 with most comments in the last two). The time-series tests have little power, and many tests were run.
- **Shared comment section.** The Fed comments are shared with the 25 bp and 50 bp markets.
- **Model error.** The model makes mistakes (macro F1 about 0.68 to 0.71). The notebook also shows a YES share corrected for them.
- **Label audits.** The TikTok audit was not blind to model answers. 18% of Bitcoin reserve labels were changed on an AI assistant's suggestion. Both are disclosed in the notebook.
- **Commenters are not traders.** A few very active accounts write many comments.

## License

Code and my hand labels: MIT (see `LICENSE`). Polymarket comment text and prices remain subject to Polymarket's terms.
