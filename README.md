# EEG focused task vs rest (Emotiv EPOC X)

Analysis code for *Decoding Attentional States: An EEG-Based Brain-Computer Interface Framework during a Continuous Performance Task* (Aldayel & Alrumaih).

- `Rakkiz_EEG_focus_vs_rest.ipynb` — full pipeline: preprocessing (filters, ICA), epoching, labelling, exclusions, balancing, features, cross-validated evaluation, tables and figures.
- `requirements.txt` — package versions (Python 3.13.18). Random seed: 42.

**Data:** participant EEG data are not shared publicly (available from the corresponding author on reasonable request). The required file format is described in the notebook.

**Run:** set `DATA_DIR` in the notebook and run all cells; tables and figures are saved to `outputs/`.
