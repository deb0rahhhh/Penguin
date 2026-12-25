# Python System Monitor

A personal project, built between 12 November and 2 December 2026. It is a Python script that records my laptop's CPU, temperature and memory readings to a CSV file every few seconds, and keeps going if the temperature source drops out.

## Problem
I wanted to move past learning Python concepts one at a time and build something that collects real data over time. The script needed to:
- take readings automatically, without being restarted
- add to earlier data instead of overwriting it
- survive losing one of its data sources

## Data
Each reading has eight fields: CPU usage (%), CPU temperature (°C), memory usage (%), total, used and available memory (GiB), date and time.

`system_monitor.csv` holds 58 sample readings, taken in several short runs on 24 November 2026:

```csv
cpu_usage,cpu_temp,ram_percentage,total_ram,used_ram,available_ram,date,time
20.0,54.0 °C,89.7,7.72,6.92,0.79,24-11-2026,00:06:30
```

## Approach
- Used `psutil` to read CPU and memory use, converting bytes to GiB
- Requested the CPU temperature from LibreHardwareMonitor's local web server, and searched its nested JSON for the right sensor
- Combined each set of readings into one dictionary with a timestamp
- Appended each record to the CSV, writing the header only when the file is new or empty
- Caught connection errors, so the temperature is left blank and everything else is still recorded
- Handled Ctrl+C so the script stops cleanly

## Results
The script runs until it is stopped, taking a reading about every six seconds: a five-second wait plus one second to measure CPU use. If LibreHardwareMonitor closes, it keeps logging the other fields, and the temperature returns once the connection does.

I tested seven cases by hand:
- normal data collection
- creating the CSV and adding to it
- not repeating the header
- losing the LibreHardwareMonitor connection
- restoring that connection while running
- running continuously
- stopping with Ctrl+C

## Tech stack
Python, psutil, urllib, JSON, CSV, LibreHardwareMonitor, Git

## What's in this repo
- `pyScript.py`: the system monitor
- `system_monitor.csv`: sample readings
- `hello.py`, `hello2.py`, `script2.py`: early practice scripts, not part of the monitor

## How to run
You need Python 3 and, for temperature readings, Windows with [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor).

1. Open LibreHardwareMonitor and turn on its web server on port 8085. Check that `http://localhost:8085/data.json` opens in a browser.
2. Run:

```bash
git clone https://github.com/deb0rahhhh/Penguin.git
cd Penguin
pip install psutil
python pyScript.py
```

3. Press Ctrl+C to stop.

Without LibreHardwareMonitor the script still runs and leaves the temperature blank. The web address, file name and delay are set at the top of `pyScript.py`.

## Limitations
- The path to the temperature sensor matches my laptop, so other hardware may need a small change.
- It handles connection errors, but not every possible error, such as malformed JSON.
- It has to be started by hand.

## Next steps
These are planned and not built yet:
- clean and validate the readings
- load them into a relational database
- use SQL to look at how performance changes over time

## Reflection
This project gave me practice in pulling data from more than one source, working with nested JSON, handling errors, and refactoring code so it is easier to maintain. I built it in small steps, and the commit history shows each one.
