# Traffic Prediction Dataset

This repository contains a single Colaboratory-exported Python script,
`traffic_pred.py.py`, that forecasts smart-city traffic. It:

- downloads the train/test CSVs from GitHub at runtime (needs network access),
- trains a Keras LSTM (100 epochs) to forecast traffic across 4 junctions,
- trains scikit-learn `RandomForestClassifier` and `DecisionTreeClassifier`,
- produces matplotlib plots via `plt.show()`.

`Dataset.csv` is a separate sample dataset and is not consumed by the script.

## Cursor Cloud specific instructions

### Environment
- The code is Colab-era and requires the **Keras 2 API** (`keras.backend.sqrt`,
  `keras.initializers.he_normal`). Keras 3 (bundled with modern TensorFlow on
  Python 3.12) removes these, so the project runs on **Python 3.11** with a
  pinned stack in `requirements.txt` (TensorFlow 2.15 / Keras 2.15, numpy 1.26,
  pandas 2.1). `python3.11` is installed system-wide (deadsnakes) and the virtual
  environment lives at `.venv/`. Activate with `source .venv/bin/activate`.

### Run
- Run the app: `MPLBACKEND=Agg python "traffic_pred.py.py"` (note the double
  `.py.py` extension). It takes ~30s (100 LSTM epochs on CPU) and prints the
  Random Forest / Decision Tree accuracy at the end.
- `MPLBACKEND=Agg` is required in headless mode: the script calls `plt.show()`,
  which otherwise warns/blocks with no display. Under `Agg` the plot windows are
  no-ops (a `FigureCanvasAgg is non-interactive` warning is expected/harmless).
- Set `TF_CPP_MIN_LOG_LEVEL=2` to silence verbose TensorFlow/oneDNN startup logs.
- The script fetches data from `raw.githubusercontent.com`, so network egress is
  required.

### Lint / Test / Build
- There is no lint config, test suite, or build step. Use
  `python -m py_compile "traffic_pred.py.py"` as a basic syntax check.
