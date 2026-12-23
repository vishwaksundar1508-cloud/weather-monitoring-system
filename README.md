# Weather Monitoring and Alert System

A menu-free C application that records temperature, humidity, rainfall and wind speed readings from weather stations at different times and locations. It calculates averages for each sensor type, finds the maximum temperature, raises alerts when a reading crosses a configured threshold, and stores readings and alert history in files so data is kept between runs.

This project was built as a C Programming mini project in the Department of Computer Science and Engineering (Academic Year 2026–2027).

## Features

- Record readings (temperature, humidity, rainfall, wind speed) per station and date
- Calculate the average value for each sensor type
- Find the maximum recorded temperature with its station and date
- Generate alerts for high temperature, heavy rain and high wind using shared thresholds
- Save readings to `readings.txt` and load them back
- Append alert history to `alerts.log`

## C Concepts Demonstrated

| Concept | Where it is used |
|---|---|
| Arrays | `WeatherReading readings[MAX_READINGS]` stores multiple records |
| Functions | `recordWeather`, `calculateAverage`, `findMaximumTemperature`, `generateAlert`, `saveReadings`, `loadReadings`, `saveAlert` |
| Pointers | Statistics and file functions take `const WeatherReading *` and traverse the array with pointer arithmetic |
| Structures | `WeatherStation`, `WeatherReading`, `WeatherAlert` |
| Union | `SensorValue` holds one sensor value in shared memory |
| File pointers | `FILE *` with `fopen`, `fprintf`, `fscanf`, `fclose` |
| `auto` | Temporary variable inside `generateAlert` |
| `register` | Loop counter in `calculateAverage` |
| `static` | `totalRecorded` counter inside `recordWeather` |
| `extern` | Alert thresholds defined in `config.c`, declared in `weather.h` |

## Project Structure

```
.
├── weather.h   # Structures, union, constants, extern declarations, prototypes
├── weather.c   # Recording, statistics, alert generation and file handling
├── config.c    # Definitions of the shared alert thresholds
└── main.c      # Demo program that records sample data and runs each operation
```

## Alert Thresholds

Defined in `config.c`:

| Threshold | Value | Alert label |
|---|---|---|
| `TEMP_HIGH_THRESHOLD` | 35.0 °C | `HIGH TEMP` |
| `RAIN_HEAVY_THRESHOLD` | 30.0 mm | `HEAVY RAIN` |
| `WIND_HIGH_THRESHOLD` | 40.0 km/h | `HIGH WIND` |

## Requirements

- A C compiler supporting C99, such as GCC or Dev-C++
- Windows, Linux or macOS
- Local storage for `readings.txt` and `alerts.log`

## Build and Run

Compile with warnings enabled:

```bash
gcc -Wall -Wextra -std=c99 main.c weather.c config.c -o weather
```

Run:

```bash
./weather        # Linux / macOS
weather.exe      # Windows
```

The demo program uses built-in sample readings, so no keyboard input is needed.

## Sample Output

```
Thresholds (config.c): temp > 35.0 C, rain > 30.0 mm, wind > 40.0 km/h

Total readings recorded (static counter): 8
Readings stored in array: 8

Average temperature: 33.90 C
Average rainfall: 23.75 mm
Maximum temperature: 38.10 C (reading #8, station 2)

Alerts:
 HIGH TEMP: 36.20 (station 1, 05/12/2026)
 HEAVY RAIN: 45.50 (station 2, 05/12/2026)
 HIGH WIND: 55.00 (station 2, 06/12/2026)
 HIGH TEMP: 38.10 (station 2, 06/12/2026)

Saved 8 readings to readings.txt, loaded 8 back.
sizeof(SensorValue) = 4 bytes, shared by all sensor types
```

## Output Files

- `readings.txt`: one reading per line in the form `stationId day month year sensor value`
- `alerts.log`: alert history, appended on every run in the form `TYPE | value=... | station=... | dd/mm/yyyy`

## Future Improvements

- Interactive data entry
- Timestamps with time of day
- Per-location summaries
- Daily and monthly averages
- Validation of out-of-range sensor values

## Team

| Name | Register No. |
|---|---|
| Vishwak Sundar A | 26CS430 |
| Yashwant KM | 26CS433 |
| Sarvesh G | 26CS441 |
| Saravana Ganesh R | 26CS471 |
| Kamalesh R | 26CS473 |

## License

This project was created for academic purposes.
