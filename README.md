# Halden Trail: refund desk

Built and released by trp2-harness. Current release: 1.1.0. Policy versions: policy-v1, policy-v2.

- `mold/mold.json`: what this app does and why (rules, parameters with their sources, defaults).
- `mold/policy.json`: the policy as data the app loads.
- `refund_desk/`: the app. Decisions are plain code (`engine.py`); a model only reads messages (`extract.py`).
- `tests/`: the builder's tests. The holdout checks live elsewhere.
