# Third-party code and data

No third-party code or data. The generator (`code/synthworld.py`, `code/socreach.py`) is written for this series and
depends only on NumPy and Pillow. `code/socreach.py` writes the dataset in the LeRobotDataset v3 format through the
LeRobot 0.7.0 API (Apache-2.0, not included); `code/eval_socreach.py` loads LeRobot policies for the closed-loop test.
The Sort-of-CLEVR task (Santoro et al., NeurIPS 2017) inspired the scene design; no code is taken from it.
