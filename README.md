# Arduino to Excel

My Arduino sends keypad events and sensor readings to a Python script. It saves them in a CSV file so I can review them in Excel.

## Generate the dashboard from the sample data

```sh
python -m pip install -r requirements.txt
python python/update_dashboard.py
```

Open `dashboard/Smart_Security_Auto_Dashboard.xlsx` to see the charts.

For live readings, follow the [wiring guide](docs/pinout.md) and [setup notes](docs/software_setup.md). Set the port in [the logger](python/arduino_python.py) and close Serial Monitor before running it.

[Photos](images/) · [Walkthrough](docs/project_walkthrough.md)
