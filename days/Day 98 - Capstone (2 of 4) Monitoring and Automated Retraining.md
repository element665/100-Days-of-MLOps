Prompt

The xFusionCorp Industries MLOps team is operating a fraud-detector in production. The live transaction stream has shifted away from the distribution the deployed model was trained on. `fraud-detector` is at **version 1** with the **`production`** alias. Your task is to build the automated retraining loop: complete `retrain_if_drift.py` so it detects drift and—only when the data has drifted—retrains on the combined data, registers the new run as a new version, and moves the `production` alias to it. Then run it and confirm version 2 is live.

  

The **MLflow UI** (port `5000`), **Drift Report** (port `8086`), and **SeaweedFS Filer** (port `8888`) buttons at the top of the lab open the relevant UIs. Pre-staged state:

- MLflow tracking server on `:5000` (SQLite metadata, SeaweedFS artefacts at `:8333` / Filer `:8888`).
- Registered model `fraud-detector` at **version 1** with the **`production`** alias (trained on `reference.csv`).
- `/root/code/data/` holds `reference.csv` + `current.csv` (the shifted stream).
- A static-file server on `:8086` (the **Drift Report** button) serves `/root/code/reports/` — empty until the loop generates `drift.html`.
- Reference scripts under `/root/code/`: `drift.py`(Evidently drift → `drift.html` + `drift-summary.json`) and `retrain.py` (logs a `retrain` run to MLflow). Neither needs editing.
- `/root/code/retrain_if_drift.py` is scaffolded: the plumbing (running drift.py/retrain.py, finding the new run id) is written, with two `TODO` markers left for you to complete.

The end state must include:

- `/root/code/retrain_if_drift.py` registers a new version and moves the alias in code (the automation).
- `/root/code/reports/drift.html` exists; the Evidently summary records `dataset_drift=True`.
- The `fraud-detection` experiment contains a run named `retrain`.
- The registered model `fraud-detector` has **at least version 2**, sourced from the `retrain` run.
- The `production` alias on `fraud-detector` points at version 2 (or higher) — no longer at version 1.

> Drift-triggered retraining is the closed loop of production ML: a monitor quantifies the shift, a gate decides whether retraining is warranted, and promotion swaps the serving alias to the new version. Wiring detect → retrain → promote into one script is the difference between 'we retrain when someone notices' and 'the system retrains itself'.

---

Solution

retrain_if_drift.py (Original)

```python
"""Drift-triggered retraining for fraud-detector.

One command closes the loop: detect drift -> (only if drifted) retrain
on the combined data -> register the new run as a `fraud-detector`
version -> move the `production` alias to it. This is the "automated
retraining" the lab is about -- no manual clicking in the MLflow UI.

The plumbing to run the provided drift/retrain scripts and to find the
new run id is written for you. Author the two TODOs.
"""
from __future__ import annotations

import json
import subprocess
import sys
from pathlib import Path

import mlflow

HERE = Path(__file__).resolve().parent
TRACKING_URI = "http://localhost:5000"
MODEL_NAME = "fraud-detector"
ALIAS = "production"

mlflow.set_tracking_uri(TRACKING_URI)
client = mlflow.tracking.MlflowClient()


def _run(script: str) -> None:
    """Run one of the provided scripts (drift.py / retrain.py)."""
    subprocess.check_call([sys.executable, str(HERE / script)])


def _latest_retrain_run_id() -> str:
    exp = client.get_experiment_by_name("fraud-detection")
    runs = client.search_runs(
        [exp.experiment_id],
        filter_string="tags.mlflow.runName = 'retrain'",
        order_by=["attributes.start_time DESC"],
        max_results=1,
    )
    if not runs:
        raise SystemExit("no `retrain` run found after retraining")
    return runs[0].info.run_id


# --- 1. Detect drift (writes reports/drift-summary.json + drift.html).
_run("drift.py")
summary = json.loads((HERE / "reports" / "drift-summary.json").read_text())
drifted = bool(summary.get("dataset_drift"))
print(f"[loop] dataset_drift={drifted}")

# TODO 1: Gate retraining on drift. If the model has NOT drifted, print
# that no retraining is needed and exit 0 -- do not retrain or promote.
# (Only reach the steps below when drifted is True.)


# --- 2. Retrain on the combined data (logs a `retrain` run to MLflow).
_run("retrain.py")
run_id = _latest_retrain_run_id()
print(f"[loop] retrained: run_id={run_id}")

# TODO 2: Promote the retrained model automatically. Register
# runs:/<run_id>/model as a new version of MODEL_NAME, then move the
# ALIAS (`production`) onto that new version so the serving layer picks
# it up -- use mlflow.register_model(...) and
# client.set_registered_model_alias(...).
```

TODO section

```python
# TODO 1: Gate retraining on drift. If the model has NOT drifted, print
# that no retraining is needed and exit 0 -- do not retrain or promote.
# (Only reach the steps below when drifted is True.)
if not drifted:
    print("no retraining needed")
    sys.exit(0)
    

# TODO 2: Promote the retrained model automatically. Register
# runs:/<run_id>/model as a new version of MODEL_NAME, then move the
# ALIAS (`production`) onto that new version so the serving layer picks
# it up -- use mlflow.register_model(...) and
# client.set_registered_model_alias(...).
mv = mlflow.register_model(
    f"runs:/{run_id}/model",
    MODEL_NAME
)

client.set_registered_model_alias(
    MODEL_NAME,
    ALIAS,
    mv.version
)

print(f"[loop] promoted: {MODEL_NAME} version {mv.version} to @{ALIAS}")
print("done")
```

retrain_if_drift.py (Final)

```python
"""Drift-triggered retraining for fraud-detector.

One command closes the loop: detect drift -> (only if drifted) retrain
on the combined data -> register the new run as a `fraud-detector`
version -> move the `production` alias to it. This is the "automated
retraining" the lab is about -- no manual clicking in the MLflow UI.

The plumbing to run the provided drift/retrain scripts and to find the
new run id is written for you. Author the two TODOs.
"""
from __future__ import annotations

import json
import subprocess
import sys
from pathlib import Path

import mlflow

HERE = Path(__file__).resolve().parent
TRACKING_URI = "http://localhost:5000"
MODEL_NAME = "fraud-detector"
ALIAS = "production"

mlflow.set_tracking_uri(TRACKING_URI)
client = mlflow.tracking.MlflowClient()


def _run(script: str) -> None:
    """Run one of the provided scripts (drift.py / retrain.py)."""
    subprocess.check_call([sys.executable, str(HERE / script)])


def _latest_retrain_run_id() -> str:
    exp = client.get_experiment_by_name("fraud-detection")
    runs = client.search_runs(
        [exp.experiment_id],
        filter_string="tags.mlflow.runName = 'retrain'",
        order_by=["attributes.start_time DESC"],
        max_results=1,
    )
    if not runs:
        raise SystemExit("no `retrain` run found after retraining")
    return runs[0].info.run_id


# --- 1. Detect drift (writes reports/drift-summary.json + drift.html).
_run("drift.py")
summary = json.loads((HERE / "reports" / "drift-summary.json").read_text())
drifted = bool(summary.get("dataset_drift"))
print(f"[loop] dataset_drift={drifted}")

if not drifted:
    print("no retraining needed")
    sys.exit(0)

# --- 2. Retrain on the combined data (logs a `retrain` run to MLflow).
_run("retrain.py")
run_id = _latest_retrain_run_id()
print(f"[loop] retrained: run_id={run_id}")


mv = mlflow.register_model(
    f"runs:/{run_id}/model", 
    MODEL_NAME
)

client.set_registered_model_alias(
    MODEL_NAME,
    ALIAS,
    mv.version
)

print(f"[loop] promoted: {MODEL_NAME} version {mv.version} to @{ALIAS}")
print("done")
```

Run the updated scaffold

```shell
python3 retrain_if_drift.py
```

Output

```shell
Drift report saved to /root/code/reports/drift.html
Dataset drift: True. Drifted columns: 3.
Drift detected. Run retrain.py to train a new model on the union of reference + current.
[loop] dataset_drift=True
2026/11/30 15:57:58 WARNING mlflow.utils.autologging_utils: MLflow autologging encountered a warning: "/usr/local/lib/python3.12/dist-packages/mlflow/types/utils.py:440: UserWarning: Hint: Inferred schema contains integer column(s). Integer columns in Python cannot represent missing values. If your input data contains missing values at inference time, it will be encoded as floats and will cause a schema enforcement error. The best way to avoid this problem is to infer the model schema based on a realistic data sample (training dataset) that includes missing values. Alternatively, you can declare integer columns as doubles (float64) whenever these columns may have missing values. See `Handling Integers With Missing Values <https://www.mlflow.org/docs/latest/models.html#handling-integers-with-missing-values>`_ for more details."
2026/11/30 15:57:58 WARNING mlflow.utils.autologging_utils: MLflow autologging encountered a warning: "/usr/local/lib/python3.12/dist-packages/mlflow/types/utils.py:440: UserWarning: Hint: Inferred schema contains integer column(s). Integer columns in Python cannot represent missing values. If your input data contains missing values at inference time, it will be encoded as floats and will cause a schema enforcement error. The best way to avoid this problem is to infer the model schema based on a realistic data sample (training dataset) that includes missing values. Alternatively, you can declare integer columns as doubles (float64) whenever these columns may have missing values. See `Handling Integers With Missing Values <https://www.mlflow.org/docs/latest/models.html#handling-integers-with-missing-values>`_ for more details."
2026/11/30 15:57:58 WARNING mlflow.sklearn: Saving scikit-learn models in the pickle or cloudpickle format requires exercising caution because these formats rely on Python's object serialization mechanism, which can execute arbitrary code during deserialization. The recommended safe alternative is the 'skops' format. For more information, see: https://scikit-learn.org/stable/model_persistence.html
/usr/local/lib/python3.12/dist-packages/sklearn/metrics/_classification.py:3424: FutureWarning: `y_pred` was renamed to `y_proba` in version 1.9 and will be removed in 1.11. Use `y_proba` instead.
  warnings.warn(
Logged retrain run id=b3cdf36f4e344f2894a98d94047d4ee1
🏃 View run retrain at: http://localhost:5000/#/experiments/1/runs/b3cdf36f4e344f2894a98d94047d4ee1
🧪 View experiment at: http://localhost:5000/#/experiments/1
[loop] retrained: run_id=b3cdf36f4e344f2894a98d94047d4ee1
Registered model 'fraud-detector' already exists. Creating a new version of this model...
2026/11/30 15:58:03 WARNING mlflow.tracking._model_registry.fluent: Run with id b3cdf36f4e344f2894a98d94047d4ee1 has no artifacts at artifact path 'model', registering model based on models:/m-c118b2fb2a20452c941151ebe810ffe9 instead
2026/11/30 15:58:03 INFO mlflow.store.model_registry.abstract_store: Waiting up to 300 seconds for model version to finish creation. Model name: fraud-detector, version 2
Created version '2' of model 'fraud-detector'.
[loop] promoted: fraud-detector version 2 to @production
done
```

---
### Verification

End State Script

```shell
#!/bin/bash

set -e

MLFLOW=http://localhost:5000
MODEL=fraud-detector
ALIAS=production
EXP_ID=1

echo "=== Drift report ==="
test -f /root/code/reports/drift.html
jq -e '.dataset_drift == true' /root/code/reports/drift-summary.json

echo "=== Latest retrain run ==="
RUN_ID=$(curl -s -X POST "$MLFLOW/api/2.0/mlflow/runs/search" \
  -H "Content-Type: application/json" \
  -d "{\"experiment_ids\": [\"$EXP_ID\"], \"filter\": \"tags.mlflow.runName = 'retrain'\", \"order_by\": [\"attributes.start_time DESC\"], \"max_results\": 1}" \
  | jq -r '.runs[0].info.run_id')

test -n "$RUN_ID"
echo "Retrain run: $RUN_ID"

echo "=== Production model ==="
MV=$(curl -s "$MLFLOW/api/2.0/mlflow/registered-models/alias?name=$MODEL&alias=$ALIAS")

VERSION=$(echo "$MV" | jq -r '.model_version.version')
PROMOTED_RUN=$(echo "$MV" | jq -r '.model_version.run_id')

echo "Model: $MODEL"
echo "Version: $VERSION"
echo "Alias: $ALIAS"
echo "Source run: $PROMOTED_RUN"

test "$VERSION" -ge 2
test "$RUN_ID" = "$PROMOTED_RUN"

echo "=== All end-state checks passed ==="
```

Output

```shell
=== Drift report ===
true
=== Latest retrain run ===
Retrain run: b3cdf36f4e344f2894a98d94047d4ee1
=== Production model ===
Model: fraud-detector
Version: 2
Alias: production
Source run: b3cdf36f4e344f2894a98d94047d4ee1
=== All end-state checks passed ===
```

---
### UI Verification

Drift Report UI

![screenshot](<../screenshots/Screenshot Day 98 Drift Report.png>)

Retraining run logged in the `fraud-detection` experiment

![screenshot](<../screenshots/Screenshot Day 98 MLflow runs.png>)

`fraud-detector` version 2 with `production` alias

![screenshot](<../screenshots/Screenshot Day 98 MLflow registered models.png>)
![screenshot](<../screenshots/Screenshot Day 98 MLflow registered model details.png>)

Source run details for the promoted version

![screenshot](<../screenshots/Screenshot Day 98 MLflow retrain run.png>)

Artifact-storage overview

![screenshot](<../screenshots/Screenshot Day 98 SeaweedFS UI.png>)