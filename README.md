# Arduino Monitoring Dashboard | Serial to Excel

An Arduino Uno checks a keypad PIN and reads temperature, humidity and distance. A Python logger writes access events and sensor readings to CSV. A second script turns the CSV into an Excel dashboard with summaries and charts.

![Arduino sends serial readings to Python, which logs CSV records and generates an Excel dashboard](docs/project-flow.svg)

![Arduino Uno with the monitoring hardware](images/hardware_setup.jpg)

[Project walkthrough](docs/project_walkthrough.md) · [Wiring close-up](images/hardware_closeup.jpg)

## Generate the dashboard from the sample data

From the repository root, run:

```bash
python -m pip install -r requirements.txt
python python/update_dashboard.py
```

Open `dashboard/Smart_Security_Auto_Dashboard.xlsx`. The [included CSV](data/arduino_data.csv) contains **22 access events** (17 granted and 5 denied). The workbook has a data sheet, summary dashboard and chart data. This path can be reproduced without an Arduino. The last sample with sensor values records **27.3 °C**, **48.3% relative humidity**, and **7.8 cm**. The CSV preserves missing readings for denied attempts.

![Sample CSV access events: 17 granted and 5 denied](docs/sample-access-summary.svg)

## Collect live readings

1. Follow the [pinout](docs/pinout.md) and [software setup](docs/software_setup.md). Upload the [Arduino sketch](arduino/Smart_Security_System/Smart_Security_System.ino).
2. Set `PORT` in [arduino_python.py](python/arduino_python.py) to the board’s serial port. The default is `COM4`. Close Arduino Serial Monitor before starting the logger.
3. Run `python python/arduino_python.py`. Access attempts append to the CSV and trigger a rebuild of the workbook.

A denied attempt leaves the sensor fields empty. An invalid distance reading is recorded as `ERROR`. On this prototype, two keypad columns share the Arduino Uno’s D0/D1 serial pins, which can interfere with keypad or serial communication.

[Standalone LCD monitor](https://github.com/surajrawatdavstudent-creator/Arduino-Smart-Security-Monitoring-System) · [Excel workbook details](dashboard/README.md) · [MIT license](LICENSE)
