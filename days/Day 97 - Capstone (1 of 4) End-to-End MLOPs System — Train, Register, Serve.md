Prompt

The xFusionCorp Industries MLOps team is standing up the serving path of their `fraud-detector` platform — the route a model takes from a training run to a live prediction endpoint. The backing stack is already running: a SeaweedFS object store (with a seeded training dataset) and an MLflow tracking server. Your task is to drive that path end to end: run the training script to produce a run, complete `register.py` so it registers the run as the `fraud-detector` model and assigns the `production` alias, then start the FastAPI inference server so it serves live predictions from the aliased model.

  

The **MLflow UI** and **SeaweedFS Filer** buttons at the top of the lab open those UIs. Pre-staged state:

- SeaweedFS bucket `data` holds `transactions.csv`; the `mlflow-artifacts` bucket is empty until a run logs to it.
- MLflow experiment `fraud-detection` does not exist yet and the Model Registry is empty.
- Under `/root/code/`: `train.py`, `serve.py`, and `config.yaml` are reference scripts (no edits needed); `register.py` ships with its register + promote step as an unfinished `TODO` for you to complete. train.py reads the dataset from SeaweedFS and logs the run + artefacts to MLflow; the FastAPI server's background loader polls the registry for `models:/fraud-detector@production` and loads the model once the alias exists.

The end state must include:

- MLflow experiment `fraud-detection` has at least one run; run artefacts are in the `mlflow-artifacts`SeaweedFS bucket.
- A Registered Model named `fraud-detector` exists with the `production` alias assigned to the version sourced from the run, set in code by `register.py`.
- `POST http://localhost:8085/predict` with `{"features": [100.5, 12, 3]}` returns `{"prediction": 0}` or `{"prediction": 1}` (tests poll up to 60 s).

> This task builds the serving path of the platform: training logs a run + artefacts to MLflow (backed by SeaweedFS object storage), the registry `production` alias is the stable handle production code targets (`models:/fraud-detector@production`), and the serving process resolves that alias at load time — so promoting a new model later is an alias move, not a redeploy.

---

Solution

register.py (Original)

```python
"""Register the trained run as `fraud-detector` and promote it.

train.py logs a run to the `fraud-detection` experiment. This script
turns that run into the model the serving layer targets: it registers
`runs:/<run_id>/model` as a version of `fraud-detector`, then puts the
`production` alias on that version. serve.py resolves
`models:/fraud-detector@production`, so this alias is the handoff from
training to serving.

The run lookup is written for you. Author the TODO, then run:
    python3 /root/code/register.py
"""
from __future__ import annotations

import mlflow

TRACKING_URI = "http://localhost:5000"
MODEL_NAME = "fraud-detector"
ALIAS = "production"

mlflow.set_tracking_uri(TRACKING_URI)
client = mlflow.tracking.MlflowClient()


def _latest_run_id() -> str:
    """The most recent run id in the `fraud-detection` experiment."""
    exp = client.get_experiment_by_name("fraud-detection")
    if exp is None:
        raise SystemExit("no `fraud-detection` experiment yet -- run train.py first")
    runs = client.search_runs(
        [exp.experiment_id],
        order_by=["attributes.start_time DESC"],
        max_results=1,
    )
    if not runs:
        raise SystemExit("no runs in `fraud-detection` -- run train.py first")
    return runs[0].info.run_id


run_id = _latest_run_id()
print(f"[register] latest run_id={run_id}")

# TODO: Register runs:/<run_id>/model as a new version of MODEL_NAME,
# then move the ALIAS (`production`) onto that new version so the
# serving layer's models:/fraud-detector@production resolves. Use
# mlflow.register_model(...) and client.set_registered_model_alias(...),
# and print the version you promoted.
```

register.py (Updated)

```python
"""Register the trained run as `fraud-detector` and promote it.

train.py logs a run to the `fraud-detection` experiment. This script
turns that run into the model the serving layer targets: it registers
`runs:/<run_id>/model` as a version of `fraud-detector`, then puts the
`production` alias on that version. serve.py resolves
`models:/fraud-detector@production`, so this alias is the handoff from
training to serving.

The run lookup is written for you. Author the TODO, then run:
    python3 /root/code/register.py
"""
from __future__ import annotations

import mlflow

TRACKING_URI = "http://localhost:5000"
MODEL_NAME = "fraud-detector"
ALIAS = "production"

mlflow.set_tracking_uri(TRACKING_URI)
client = mlflow.tracking.MlflowClient()


def _latest_run_id() -> str:
    """The most recent run id in the `fraud-detection` experiment."""
    exp = client.get_experiment_by_name("fraud-detection")
    if exp is None:
        raise SystemExit("no `fraud-detection` experiment yet -- run train.py first")
    runs = client.search_runs(
        [exp.experiment_id],
        order_by=["attributes.start_time DESC"],
        max_results=1,
    )
    if not runs:
        raise SystemExit("no runs in `fraud-detection` -- run train.py first")
    return runs[0].info.run_id


run_id = _latest_run_id()
print(f"[register] latest run_id={run_id}")

mv = mlflow.register_model(
    f"runs:/{run_id}/model",
    MODEL_NAME
)

client.set_registered_model_alias(
    MODEL_NAME,
    ALIAS,
    mv.version
)

print(f"[register] promoted {MODEL_NAME} version {mv.version} to @{ALIAS}")

```

Run train script

```shell
python3 train.py
```

Output

```shell
2026/11/28 16:13:16 INFO mlflow.tracking.fluent: Experiment with name 'fraud-detection' does not exist. Creating a new experiment.
2026/11/28 16:13:18 WARNING mlflow.utils.autologging_utils: MLflow autologging encountered a warning: "/usr/local/lib/python3.12/dist-packages/mlflow/types/utils.py:440: UserWarning: Hint: Inferred schema contains integer column(s). Integer columns in Python cannot represent missing values. If your input data contains missing values at inference time, it will be encoded as floats and will cause a schema enforcement error. The best way to avoid this problem is to infer the model schema based on a realistic data sample (training dataset) that includes missing values. Alternatively, you can declare integer columns as doubles (float64) whenever these columns may have missing values. See `Handling Integers With Missing Values <https://www.mlflow.org/docs/latest/models.html#handling-integers-with-missing-values>`_ for more details."
2026/11/28 16:13:18 WARNING mlflow.utils.autologging_utils: MLflow autologging encountered a warning: "/usr/local/lib/python3.12/dist-packages/mlflow/types/utils.py:440: UserWarning: Hint: Inferred schema contains integer column(s). Integer columns in Python cannot represent missing values. If your input data contains missing values at inference time, it will be encoded as floats and will cause a schema enforcement error. The best way to avoid this problem is to infer the model schema based on a realistic data sample (training dataset) that includes missing values. Alternatively, you can declare integer columns as doubles (float64) whenever these columns may have missing values. See `Handling Integers With Missing Values <https://www.mlflow.org/docs/latest/models.html#handling-integers-with-missing-values>`_ for more details."
2026/11/28 16:13:18 WARNING mlflow.sklearn: Saving scikit-learn models in the pickle or cloudpickle format requires exercising caution because these formats rely on Python's object serialization mechanism, which can execute arbitrary code during deserialization. The recommended safe alternative is the 'skops' format. For more information, see: https://scikit-learn.org/stable/model_persistence.html
/usr/local/lib/python3.12/dist-packages/sklearn/metrics/_classification.py:3424: FutureWarning: `y_pred` was renamed to `y_proba` in version 1.9 and will be removed in 1.11. Use `y_proba` instead.
  warnings.warn(
Logged MLflow run id=6a5db9a83834425690f662b46bbdf8c4
🏃 View run able-rat-399 at: http://localhost:5000/#/experiments/1/runs/6a5db9a83834425690f662b46bbdf8c4
🧪 View experiment at: http://localhost:5000/#/experiments/1
```

Run register script

```shell
python3 register.py
```

Output

```shell
[register] latest run_id=6a5db9a83834425690f662b46bbdf8c4
Successfully registered model 'fraud-detector'.
2026/11/28 16:13:56 WARNING mlflow.tracking._model_registry.fluent: Run with id 6a5db9a83834425690f662b46bbdf8c4 has no artifacts at artifact path 'model', registering model based on models:/m-b52346fe3189447499f0975417a35644 instead
2026/11/28 16:13:56 INFO mlflow.store.model_registry.abstract_store: Waiting up to 300 seconds for model version to finish creation. Model nam
```

Run serve script

```shell
python3 serve.py
```

Output

```shell
INFO:     Started server process [3209]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8085 (Press CTRL+C to quit)
Downloading artifacts: 100%|███████████████████████████████████████████████| 5/5 [00:00<00:00, 15.69it/s]
[serve] loaded models:/fraud-detector@production
```

---
### Verification

Confirm MLflow experiment `fraud-detection` has at least one run

```shell
curl -s -X POST http://localhost:5000/api/2.0/mlflow/runs/search \
-H "Content-Type: application/json" \
-d '{"experiment_ids": ["1"], "order_by": ["attributes.start_time DESC"], "max_results": 1}' \
| jq '.runs[].info'
```

Output

```shell
{
  "run_uuid": "6a5db9a83834425690f662b46bbdf8c4",
  "experiment_id": "1",
  "run_name": "able-rat-399",
  "user_id": "root",
  "status": "FINISHED",
  "start_time": 1795900398212,
  "end_time": 1795900402415,
  "artifact_uri": "mlflow-artifacts:/1/6a5db9a83834425690f662b46bbdf8c4/artifacts",
  "lifecycle_stage": "active",
  "run_id": "6a5db9a83834425690f662b46bbdf8c4"
}
```

and run artefacts are in the `mlflow-artifacts`SeaweedFS bucket.

```shell
RUN_ID=$(curl -s -X POST http://localhost:5000/api/2.0/mlflow/runs/search \
-H "Content-Type: application/json" \
-d '{"experiment_ids": ["1"], "order_by": ["attributes.start_time DESC"], "max_results": 1}' \
| jq -r '.runs[].info.run_id')

curl -s "http://localhost:5000/api/2.0/mlflow/artifacts/list?run_id=$RUN_ID&path=model" | jq
```

Output

```shell
{
  "root_uri": "mlflow-artifacts:/1/6a5db9a83834425690f662b46bbdf8c4/artifacts"
}
```

Confirm a Registered Model named `fraud-detector` exists with the `production` alias assigned to the version sourced from the run, set in code by `register.py`

```shell
curl "http://localhost:5000/api/2.0/mlflow/experiments/get-by-name?experiment_name=fraud-detection"
```

Output

```shell
{
  "experiment": {
    "experiment_id": "1",
    "name": "fraud-detection",
    "artifact_location": "mlflow-artifacts:/1",
    "lifecycle_stage": "active",
    "last_update_time": 1795900396962,
    "creation_time": 1795900396962,
    "workspace": "default"
  }
}
```

Confirm `POST http://localhost:8085/predict` with `{"features": [100.5, 12, 3]}` returns `{"prediction": 0}` or `{"prediction": 1}`

```shell
curl -X POST http://localhost:8085/predict \
  -H "Content-Type: application/json" \
  -d '{"features": [100.5, 12, 3]}'
```

Output

```shell
{"prediction":0}
```

UI Verification

Confirm MLflow experiment `fraud-detection` has at least one run

![screenshot](<../screenshots/Screenshot Day 97 fraud-detection run.png>)
![screenshot](<../screenshots/Screenshot Day 97 run details.png>)

Run artefacts are in the `mlflow-artifacts`SeaweedFS bucket.

![screenshot](<../screenshots/Screenshot Day 97 SeaweedFS bucket.png>)

Registered Model named `fraud-detector` exists with the `production` alias assigned to the version sourced from the run, set in code by `register.py`

![screenshot](<../screenshots/Screenshot Day 97 registered model.png>)