# Wort Kettle Steam Process Dataset

This repository contains de-identified time-series data from two steam-heated wort kettles during boiling. The data include the steam flow setpoint, measured steam flow, steam valve opening, and upstream and downstream pressures. The dataset supports digital twin modeling and evaluation.

## Data fields

| Column | Description |
| --- | --- |
| `unit_id` | Kettle identifier (`unit_A` or `unit_B`) |
| `elapsed_ms` | Time in milliseconds since the first sample in the file |
| `flow_setpoint` | Steam flow setpoint |
| `steam_flow` | Measured steam flow |
| `valve_opening` | Steam valve opening |
| `upstream_pressure` | Pressure upstream of the steam valve |
| `downstream_pressure` | Pressure downstream of the steam valve |

## File naming

Each CSV contains one run. For example, `batch_01_unit_A_run_01.csv` is run 01 for kettle `unit_A` in batch group `batch_01`. Run numbers start at `01` for each batch–kettle pair.
