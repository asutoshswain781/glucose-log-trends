# GlucoseStream — CGM Simulator and Dashboard

GlucoseStream is an educational software prototype inspired by the workflow of a continuous glucose monitoring system. A software sensor simulator generates synthetic readings, a Python service receives and stores them, and a dashboard shows the incoming stream and its history.

## Why this project

The project is designed to teach practical skills for AI/ML and software roles: Python, Git/GitHub, APIs, SQL, data visualization, and a clearly evaluated ML experiment.

## Planned features

- Generate a time-stamped stream of synthetic glucose-like values.
- Receive and validate readings through a Python API.
- Store readings and optional event labels in SQLite.
- Show the latest simulated value, a time-series chart, and reading history.
- Later, explore short-horizon trend forecasting using synthetic data and report its evaluation honestly.

## Planned architecture

`Synthetic data simulator → FastAPI service → SQLite database → browser dashboard`

An optional hardware extension may use a microcontroller to transmit simulated values. It will still be a simulator, not a glucose sensor.

## Safety and privacy

This project does not measure real glucose and is not for clinical use. It does not diagnose, provide treatment guidance, or support medication decisions. Use only generated or appropriately licensed public data; do not commit personal health information, API keys, or passwords to GitHub.

## Learning roadmap

See [`docs/roadmap.md`](docs/roadmap.md) for the staged build plan. We will begin with a small Python exercise, then build each part in sequence.
