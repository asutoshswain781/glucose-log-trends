# Learning roadmap

We will build GlucoseStream one milestone at a time and explain the ideas as we use them.

1. **Python and Git basics:** use a project virtual environment and write a tiny script.
2. **Synthetic sensor:** generate timestamped demo readings. Learn Python functions, data structures, and date/time handling.
3. **API:** build a FastAPI service that validates and accepts simulated readings.
4. **Database:** save and retrieve readings with SQLite and basic SQL.
5. **Dashboard:** show the latest simulated value, a history table, and a time-series chart in a browser.
6. **Streaming behavior:** update the dashboard as new synthetic values arrive; learn polling or WebSockets when ready.
7. **AI/ML extension:** explore a narrowly scoped trend forecast using synthetic data, compare with a simple baseline, and report limitations and metrics. Do not present it as medical prediction.
8. **Portfolio finish:** document architecture, setup steps, screenshots/demo, data assumptions, and resume bullets.

## Initial architecture

`Python synthetic sensor → FastAPI → SQLite → HTML/CSS/JavaScript dashboard`

A microcontroller sending synthetic values can be an optional extension after the software version works. We will not attempt to build or modify a sensor that measures glucose in a person.
