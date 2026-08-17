Cloud and platform engineering — AWS and GCP, Kubernetes, infrastructure as code,
observability. Lately multi-account AWS platforms, EKS, and the data layer underneath
them: PostgreSQL/TimescaleDB, BigQuery, time-series ingestion and freshness monitoring.

The same work applied to ML systems — pipelines, feature contracts, model promotion,
serving, drift monitoring. The parts of ML that are mostly infrastructure problems.
Currently pointing that at fintech.

Most of it is commercial and not public. This is the part that could be.

### [fraud-detection-mlops](https://github.com/jjabuk/fraud-detection-mlops)

An evaluation rig for fraud detection on the IEEE-CIS dataset, running on GCP — Dagster,
BigQuery, LightGBM, Vertex AI, Cloud Run, OpenTofu.

The point was to find out which changes are actually measurable. Most are not: they sit
inside the run-to-run spread of the pipeline itself. What survived, what did not, and why,
is written down in
[DECISIONS.md](https://github.com/jjabuk/fraud-detection-mlops/blob/main/DECISIONS.md) and
[MEASUREMENTS.md](https://github.com/jjabuk/fraud-detection-mlops/blob/main/docs/MEASUREMENTS.md).

---

Wrocław, PL · [LinkedIn](https://www.linkedin.com/in/jakub-jewloszewicz-07478693/)
