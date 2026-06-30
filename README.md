# Traffic Computer Vision Analysis

Computer vision notebooks for traffic analysis, object detection, and YOLO-based transport scene understanding.

## Overview

每个 Cell 上面都有简短说明，建议**一格一格运行**，看清楚每一步的输出再往下走。 把所有"可调的东西"放在一个 dict 里，方便你之后改阈值时一眼就能找到。 import matplotlib.pyplot as plt

## Repository Structure

- `notebooks/`: cleaned Jupyter/Colab notebooks with descriptive filenames.
- `src/`: standalone Python scripts where available.
- `requirements.txt`: inferred Python dependencies.
- `SOURCE_MAP.md`: traceability back to original Google Drive files.

## Key Files

- `notebooks/traffic-cv-mvp-colab.ipynb` from `traffic_cv_mvp_colab.ipynb`

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open notebooks with JupyterLab, VS Code, or Google Colab. Some notebooks expect external public datasets and may need path updates before execution.

## Data Notes

Large datasets, raw CSV exports, screenshots, PDFs, private download URLs, and assignment prompt files were intentionally excluded from this public-ready package.

## Suggested GitHub Repository

`traffic-computer-vision-analysis`

## Main Dependencies

- `matplotlib`
- `numpy`
- `opencv-python`
- `ultralytics`
