Cloud, DevOps and platform engineering — AWS and GCP, Kubernetes, infrastructure as code, CI/CD, observability. Multi-account cloud platforms, container orchestration, and the data and ingestion layers underneath them.

The same work applied to ML systems — pipelines, feature contracts, model promotion, serving, drift monitoring. The parts of ML that are mostly infrastructure problems. Currently pointing that at fintech.

Most of it is commercial and not public. This is the part that could be.

### Fraud detection on IEEE-CIS, in two repositories

Deciding which columns a model may see is ad-hoc work a person drives. Training, gating and
scoring repeat on every retrain. A feature contract is the specification the first signs and
the second executes — stamped onto the model, and the scoring job refuses to run when the
file on disk disagrees.

**[ieee-cis-fraud-detection-eda](https://github.com/jjabuk/ieee-cis-fraud-detection-eda)** —
the analysis. R, eight audits, every verdict a statistic with an interval on it rather than a
threshold on a point estimate. Two CSVs from Kaggle and it runs: no cloud, no Python.

**[fraud-detection-mlops](https://github.com/jjabuk/fraud-detection-mlops)** — the pipeline.
Dagster, BigQuery, LightGBM, Vertex AI, Cloud Run, OpenTofu on GCP. The point was to find out
which changes are actually measurable. Most are not: they sit inside the run-to-run spread of
the pipeline itself. What survived and what did not is in
[DECISIONS.md](https://github.com/jjabuk/fraud-detection-mlops/blob/main/DECISIONS.md) and
[MEASUREMENTS.md](https://github.com/jjabuk/fraud-detection-mlops/blob/main/docs/MEASUREMENTS.md).

Public dataset. Neither has ever scored a live payment.

---

Wrocław, PL · [LinkedIn](https://www.linkedin.com/in/jakub-jewloszewicz-07478693/)
