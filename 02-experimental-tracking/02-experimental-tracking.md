# Important Concepts

ML Experiment: quá trình xây ML model
Experiment run: mỗi lần thử (trial) trong 1 ML experiment
Run artifact: any file that is associated with an ML run
Experiment metadata: 

# Experiment tracking:

là quá trình keep track tất cả relevant information của ML experiment bao gồm:
- Source code
- Environment
- Data
- Model
- Hyperparams
- Metrics

## Why is experiment tracking so important:

* Reproducibility
* Organization
* Optimization

## Why not tracking in spreadsheets
* Error prone
* No standard format
* ...

# MLflow

- Definition: "An open source platform for ML cycle"
- Chỉ là 1 Python package gồm 4 modules:

* Tracking
* Models
* Model Registry
* Projects

# Tracking experiments with MLflow:

- The MLFlow Tracking module allows you to organize your experiments into runs, and to keep track of:

* Parameters: Path, URL, hyperparams
* Metrics: RMSE, F1, ...
* Metadata: tag, type of algorithms
* Artifacts: files, visualization
* Models: 

- MLFlow automatically logs extra information about the run:
* Source code
* Version of code (git commit)
* Start and end time
* Author