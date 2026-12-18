# Network Traffic Anomaly Detection

Detects suspicious packets in network traffic captured with Wireshark, using an unsupervised **Isolation Forest** model. Includes a small Tkinter interface to run each step and view the results.

## Tools used

- Python
- Wireshark (packet capture)
- scikit-learn, Pandas, Matplotlib
- Tkinter (desktop interface)

## How it works

1. Capture network packets with Wireshark and export them to `dataset/network.csv`.
2. **Preprocess:** drop incomplete rows, keep the `Protocol` and `Length` columns, and encode protocol names as numbers.
3. **Train and detect:** fit an Isolation Forest (5% expected contamination) and label each packet `Normal` or `Anomaly`.
4. **Visualize:** save a bar chart of normal vs. anomalous packets.

## Project structure

```
dataset/
  network.csv              exported Wireshark capture
  processed_network.csv    preprocessed data
  anomaly_results.csv      packets labelled Normal / Anomaly
  anomaly_graph.png        results chart
src/
  preprocess.py
  train.py
  visualize.py
  app.py                   Tkinter interface
requirements.txt
```

## Run it

```bash
pip install -r requirements.txt

python src/preprocess.py
python src/train.py
python src/visualize.py

# or use the interface
python src/app.py
```

All paths are relative to the repository, so the scripts run from any folder.

## Example result

On the included capture, the model flagged 116 of 2,385 packets as anomalous.

![Anomaly graph](dataset/anomaly_graph.png)

## Limitations and next steps

- The model uses only protocol and packet length; adding source/destination, ports and timing would improve detection.
- Results are unlabelled, so there are no accuracy metrics. Testing against known attack traffic would validate it.
- Possible extension: feed alerts into a SIEM-style dashboard.
