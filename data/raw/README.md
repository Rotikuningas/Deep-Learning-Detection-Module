Training data goes here.

* `normal.log` – your own Apache access log (or one made by `docs/demo_traffic.py normal`),
  used with `python scripts/train.py --train-file ... --format apache`.
* `normalTrafficTraining.txt`, `normalTrafficTest.txt`, `anomalousTrafficTest.txt` – the CSIC 2010
  dataset, only needed for `scripts/evaluate.py` (benchmarking).
