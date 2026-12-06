# Steady: EmotiBit firmware and early model

This repo holds the original bench implementation for my Iowa State senior design work. I used it to exercise the BLE packet format on the ESP32 and run the first portable assistance model against a synthetic input.

The consolidated [Senior Design portfolio](https://github.com/sumedhs2/SeniorDesign) carries this repo's history and adds the later model evaluation, signal-quality controller, and cross-study experiments.

- [Firmware and packet decoder](EmotiBit-BLE/)
- [Portable model and demo](assistance_model/)

Run `python EmotiBit-BLE/receive.py --simulate` for a BLE packet simulation or `python assistance_model/demo.py` for a synthetic model run.
