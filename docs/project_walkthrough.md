# Project Walkthrough

## See the dashboard without hardware

1. Open the [sample CSV](../data/arduino_data.csv). It contains 17 granted and five denied events.
2. Install [the Python dependencies](../requirements.txt) and run `python python/update_dashboard.py` from the repository root.
3. Open `dashboard/Smart_Security_Auto_Dashboard.xlsx`. In Excel, compare the totals on the Dashboard sheet with the CSV.
4. Check a denied row in the Data sheet. Its temperature, humidity and distance cells are empty.

## Follow a live record

1. Use the [pinout](pinout.md) and [software setup](software_setup.md) to connect the Arduino and start the logger.
2. Submit a wrong PIN. The logger writes a denied row without sensor values.
3. Submit the demo PIN. The Arduino sends an accepted event and the sensor messages. Python writes them as a CSV row and rebuilds the workbook.
4. Keep the workbook closed while logging. After the logger reports that it updated the dashboard, stop the logger and open the workbook. The [workbook guide](../dashboard/README.md) explains its sheets.

See the [system flow](project-flow.svg) and [hardware photos](../images/README.md).
