# HTTP Anomaly Detection Module – Python

*Project for **Deep Learning in Theory and Applications**.*
> 5th semester university project

A Python-based HTTP anomaly detection module developed as part of a larger university project. It combines an autoencoder, deterministic security rules and explainable AI (XAI) to identify suspicious HTTP requests.

The module is designed to integrate with a C# backend and React frontend for monitoring an Apache web server. The broader system aims to provide intrusion detection and prevention (IDS/IPS), including the possibility of blocking suspicious IP addresses.

The main goal of this module is to learn the normal traffic patterns of a particular server and identify deviations, while providing explanations that help administrators understand why a request was flagged.




## Features

- **Autoencoder-based detection** — learns normal HTTP request patterns and identifies anomalies through reconstruction error.
- **Hybrid detection** — combines neural anomaly scores with deterministic security rules.
- **Security signatures** — detects selected patterns associated with SQL injection, XSS, path traversal and other suspicious inputs.
- **Explainable AI (XAI)** — reports reconstruction-error contributions and matched rule evidence.
- **Severity classification** — assigns heuristic severity to flagged requests.
- **Isolation Forest baseline** — provides a classical anomaly detection method for comparison.
- **Batch prediction** — supports scoring multiple HTTP requests.
- **REST API** — exposes prediction and health endpoints through FastAPI.
- **Server-specific training** — supports training on normal Apache traffic from the monitored environment.
- **Automated tests** — covers feature extraction, rules and explanation logic.

## Technologies

- Python
- PyTorch
- scikit-learn
- pandas and NumPy
- FastAPI and Pydantic
- pytest
- Apache HTTP Server
- C# backend and React frontend (broader project)

## How It Works

1. Collect HTTP requests classified as normal.
2. Extract numerical and categorical request features.
3. Fit preprocessing and train an autoencoder on normal traffic.
4. Calibrate an anomaly threshold using normal validation data.
5. Score incoming requests using reconstruction error.
6. Apply deterministic security rules.
7. Return the anomaly decision, score, severity and explanation.

A request is flagged when its reconstruction score exceeds the threshold or an active security rule matches.

The model is intended to be trained on traffic specific to the monitored server. The bundled CSIC HTTP dataset can be used for development and evaluation, but it does not replace validation on representative server traffic.

## Dataset

The model was developed and evaluated using the CSIC 2010 HTTP dataset,
which contains both normal and anomalous HTTP requests.

The autoencoder is trained on normal requests to learn legitimate traffic
patterns, while anomalous requests are used during evaluation.

The dataset is publicly accessible through the following repository:

[CSIC 2010 HTTP Dataset – Dataset Documentation](https://github.com/msudol/Web-Application-Attack-Datasets/blob/master/OriginalDataSets/csic_2010/README.md)

The model is designed to be adaptable to server-specific traffic and can
be retrained on normal requests collected from the monitored Apache server.

## Getting Started

### Requirements

- Python
- pip
- Dependencies listed in `requirements.txt` or `pyproject.toml`

### Installation

Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

Install the dependencies:

```bash
python -m pip install -e .
```

### Training

The repository includes a training script for the autoencoder and preprocessing artifacts:

```bash
python scripts/train.py --help
```

The training workflow supports normal traffic and configurable threshold calibration. Consult the script options for the exact dataset paths and arguments.

For Apache access-log scenarios, use the body-stripping option when request bodies are unavailable. Standard access logs do not ordinarily contain HTTP request bodies.

### Evaluation

Run the evaluation script:

```bash
python scripts/evaluate.py --help
```

The evaluation pipeline compares the autoencoder, deterministic rules, their combination and Isolation Forest. Metrics include precision, recall, F1-score and false-positive rate.

Trained artifacts and benchmark results are not included in the reviewed archive. Run training and evaluation before starting the API or reporting detection performance.

### Running the API

After training and confirming the model artifact path:

```bash
python -m uvicorn app.main:app --port 8000
```

Implemented endpoints:

| Endpoint | Description |
|---|---|
| `GET /health` | Health and model-loaded status |
| `POST /predict` | Score a single HTTP request |
| `POST /predict/batch` | Score multiple HTTP requests |

Interactive API documentation:

```text
http://localhost:8000/docs
```

### Example Request

```bash
curl -X POST http://localhost:8000/predict \\
  -H "Content-Type: application/json" \\
  -d '{
    "method": "GET",
    "url": "/products?id=123",
    "user_agent": "Mozilla/5.0 (compatible; Konqueror/3.5; Linux) KHTML/3.5.8 (like Gecko)",
    "body": ""
  }'
```

The prediction can include an anomaly score, decision, severity and explanation. The detector flags suspicious requests; it does not independently confirm malicious intent.

## Project Structure

```text
Deep-Learning-Detection-Module/
|
|-- app/                  # FastAPI application and request schemas
|-- data/
|   `-- raw/              # Bundled traffic datasets
|-- docs/                 # API and integration documentation
|-- scripts/              # Training, evaluation and diagnostics
|-- src/
|   `-- anomaly_detection/
|       |-- autoencoder.py    # PyTorch model
|       |-- baseline.py       # Isolation Forest baseline
|       |-- explain.py        # Explanation generation
|       |-- features.py       # HTTP feature extraction
|       |-- inference.py      # Prediction pipeline
|       |-- preprocessing.py  # Feature preprocessing
|       `-- rules.py          # Deterministic security rules
|-- tests/                # Automated tests
|-- pyproject.toml
|-- requirements.txt
`-- README.md
```

## Explainable AI

The module uses XAI as a core methodology. It provides two complementary forms of evidence:

- **Reconstruction attribution** — identifies which transformed features contributed most to the autoencoder's reconstruction error.
- **Rule evidence** — identifies the security rule, matched field and supporting evidence when a signature triggers.

These explanations describe why the detector raised an alert. They are not causal explanations or proof that a request is malicious. Severity is heuristic, and the anomaly score is not a calibrated attack probability.

## System Integration

The broader commercial project is intended to follow this architecture:

```text
Apache traffic
      |
C# backend / monitoring
      |
Python anomaly detection API
      |
Detection result and explanation
      |
React administration frontend
      |
Review and potential IP blocking
```

The Python module is responsible for request analysis. Backend integration, dashboard functionality and IP-blocking enforcement belong to the broader application and are not implemented by this module alone.

Automatic blocking requires additional safeguards, including authorization, false-positive handling, audit logging and protection against blocking legitimate users sharing an IP address.

## Testing

Run the automated test suite:

```bash
python -m pytest -q
```

The reviewed version passed 36 tests. These cover implemented unit-test cases, not real-world detection effectiveness or production performance.

## Current Limitations

- Detection effectiveness has not been established by the archived benchmark results.
- Threshold calibration does not guarantee a production false-positive rate.
- Performance may change between servers and traffic distributions.
- Standard Apache access logs provide less information than full HTTP requests.
- Security signatures do not provide comprehensive attack coverage.
- API authentication, rate limiting and production hardening require additional work.
- The module should not be treated as a standalone production IPS.

## Future Improvements

- Validate on independent traffic from the monitored Apache server.
- Compare full-request and access-log-only detection.
- Evaluate explanation quality and robustness under controlled transformations.
- Add API integration and performance tests.
- Improve dependency reproducibility and CI.
- Integrate with the C# backend and React dashboard.
- Introduce safe, auditable IP-blocking workflows.

## Academic Context

This module is part of a commercial-track university project focused on explainable HTTP anomaly detection and its integration into a broader IDS/IPS-style application.
