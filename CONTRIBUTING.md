# Contributing to Autonomous Parcel Sorting & Warehouse SCADA System

Thank you for your interest in contributing to this project! Whether you are fixing a bug, improving computer vision accuracy, refining robot kinematics, or enhancing the Web SCADA dashboard, your contributions are welcome.

## How to Contribute

1. **Fork the repository** and create a feature branch from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. **Follow the directory structure**:
   - Embedded ESP32 / ESP32-S3 firmware changes belong in `firmware/`.
   - Desktop vision, conveyor, and 6-DOF robot arm control changes belong in `software/pc-control/`.
   - FastAPI backend, frontend templates, and Docker changes belong in `software/web-scada/`.
   - CAD assemblies, schematics, and printable labels belong in `hardware/`.
   - System diagrams and documentation belong in `docs/`.
3. **Never commit secrets or local environment files**:
   - Do not commit `.env` files, API keys, or local `.db` database dumps. Always update `.env.example` when adding new environment variables.
4. **Run automated tests before submitting a pull request**:
   - Ensure all existing tests in `MachineVision` and `SortingStation` pass without regressions.
5. **Submit a Pull Request**:
   - Provide a clear summary of your changes, the motivation behind them, and how they were tested.
