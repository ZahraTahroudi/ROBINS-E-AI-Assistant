[![DOI](https://zenodo.org/badge/1480357140.svg)](https://doi.org/10.5281/zenodo.24741275)

# ROBINS-E AI Assistant

A browser-based tool that helps reviewers complete **ROBINS-E** (Risk Of Bias In Non-randomized Studies – of Exposures, launch version March 2024) assessments. It uses a large language model to produce a **draft** assessment from a study's full-text PDF.

It was developed for a systematic review of **bisphenol and phthalate exposure and male reproductive outcomes** (semen parameters, sperm DNA methylation, sperm RNA, sperm DNA fragmentation). The output follows the structure of the DistillerSR ROBINS-E form.

> **The tool supports reviewers; it does not replace them.** In our review, two reviewers independently assessed each study, then reviewed the AI-generated assessment, and agreed final judgements by discussion.

---

## What it does

1. You upload the full-text PDF of a study.
2. The tool sends the PDF and a detailed instruction prompt to the Anthropic Claude API.
3. The model returns a structured draft covering:
   - Sections A–E (result assessed, triage, analysis description, causal effect of interest, confounders)
   - Signalling questions for Domains 1–7, with justifications
   - Predicted direction of bias and whether bias threatens the conclusions, for each domain
   - A suggested overall judgement (to be confirmed by the reviewer)
4. The draft is shown on screen and can be copied or downloaded as a text file for entry into DistillerSR.

The prompt applies the ROBINS-E conditional logic (e.g. the early stop at Section B) and review-specific decision rules (pre-specified confounders, default directions of bias). The full prompt is in the HTML file (search for `const sys=`).

## How to use it

1. **Download** `ROBINS-E_AI_Assistant_v47.html`.
2. **Open it** in a modern web browser (Chrome, Edge, Firefox). No installation is needed.
3. **Enter your Anthropic API key.** You need your own key from https://console.anthropic.com. Each assessment uses paid API credit.
4. **Upload the study PDF** (full text, including supplementary material where possible).
5. *(Optional)* Add the exposure, outcome or confounders of interest.
6. Click **Run Assessment** and wait (usually 1–3 minutes).
7. **Check every answer against the paper** before entering it in your review software.

## Technical details

| Item | Detail |
|---|---|
| Format | Single self-contained HTML/JavaScript file; no server or database |
| Model | Anthropic Claude, model ID set in the file (`claude-sonnet-4-20250514` in this version) |
| Settings | Maximum output 12,000 tokens; default sampling temperature |
| Data flow | The PDF is sent from your browser directly to the Anthropic API. Nothing is stored by the tool. |
| API key | Used only in your browser session; not saved |

## Limitations

- **Scope.** The prompt is calibrated for bisphenol/phthalate exposure and male reproductive outcomes. It will not give valid assessments for other exposures or outcomes without changes.
- **Not a replacement for reviewers.** The model can misread tables, miss information in supplementary files, or pick the wrong result. All outputs must be checked by trained reviewers.
- **Run-to-run variation.** Large language model outputs are not fully deterministic. The same paper can receive slightly different answers on different runs.
- **Review-specific rules.** Some answers follow fixed decision rules agreed by the review team (e.g. fixed text for Section D, default directions of bias). These reflect our protocol and may not suit other reviews.
- **Domain judgements.** Domain-level risk-of-bias judgements were derived in DistillerSR from the signalling-question answers; the overall judgement is made by the reviewer.
- **Model availability.** Results depend on the model version. If the model is updated or retired, the tool may behave differently and should be re-checked.
- **Data privacy and copyright.** Full-text PDFs are sent to a third-party API. Check that this is allowed under your institution's and publishers' rules.

## How to cite

If you use this tool, please cite it as described in [`CITATION.cff`](CITATION.cff) (GitHub shows a "Cite this repository" button), and cite ROBINS-E:

> Higgins JPT, Morgan RL, Rooney AA, et al. A tool to assess risk of bias in non-randomized follow-up studies of exposure effects (ROBINS-E). *Environment International*. 2024;186:108602.

## Licence

Released under the MIT Licence (see [`LICENSE`](LICENSE)).
