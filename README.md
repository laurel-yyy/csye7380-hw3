# CSYE 7380 · Assignment III: The VAE Meets the Agent

| file | what |
|---|---|
| `VAE_Meets_Agent.ipynb` | the full notebook, executed top to bottom with outputs |
| `VAE_Meets_Agent.html` | HTML export of the same notebook |
| `reports/<run-id>/report.md` | reports published by the VAE Auditor agent (Question 2), each with its contact-sheet figures |

* **Question 1**: β-VAE comparison (β = 0, 0.1, 1, 4 at 2-D; β = 1 at 20-D) and a reconstruction-error anomaly detector
  trained without the digit 4.
* **Question 2**: a Gemini (`gemini-flash-lite-latest`) agent with four tools (`score_batch`, `check_scores`,
  `save_contact_sheet`, `publish_report`) that audits a 200-image batch and uploads its report here through the GitHub Contents API.
  The three report folders are the main run (2b) and the prompt-injection runs before and after the fix (2c).

## Reproducing

Python 3.12, PyTorch 2.8 (CPU is enough), torchvision, scikit-learn, pandas, matplotlib, requests.

* `GEMINI_API_KEY` is read from the environment. No key or token is stored in this repository.
* `GITHUB_TOKEN` (fine-grained, Contents read/write on this repository only) is read from the environment for `publish_report`.
