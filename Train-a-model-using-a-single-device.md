# Train a model using a single device

## Prerequisites
- You have selected a device in the previous step.

<img width="auto" height="auto" alt="127 0 0 1_8000-ThingsEye-AI" src="https://github.com/user-attachments/assets/5d1f82f6-edd7-490e-8dda-e1d11e76526a" />

## Step 1: Select data
In this step, you configure the training of the model.

### Telemetry keys
This section shows all the telemetry keys (e.g., temperature, humidity, CO₂, etc.) produced by the selected device. You can train a model using a single telemetry key or multiple telemetry keys.
Click one or more telemetry keys to get historical data to train a model.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/650840bd-714e-4569-b24c-315bc03e843f" />

### Time range
Select the time range, from start to end, to filter telemetry keys from the history. The date/time format is MM-DD-YYYY HH:MM. You can use the date/time picker or just type in in the text box to replace the existing values. The End date/time picket shows the current date/time.

<img width="auto" height="137" alt="auto" src="https://github.com/user-attachments/assets/d33d48b3-f390-4c18-9256-414ffe740c9e" />

### Sampling
In ThingsBoard, telemetry data usually arrives from devices at irregular times. Your settings control how that raw data is aligned and prepared for analysis or model training. In other words, Sampling means resample.

Resampling means converting telemetry data that arrives at different timestamps into a fixed time interval.

#### 1. Single Device Example

Device A sends temperature and humidity and stored in the Things Eye as follows. Notice the timestamps are irregular.

Time | Device | Temperature | Humidity
-- | -- | -- | --
10:01 | A | 21.0 | 45
10:03 | A | 21.3 | 46
10:07 | A | 21.8 | 44
10:09 | A | 22.0 | 43


**Step 1 — Resample to 5 minutes ,for example**

The system creates a fixed time intervals.

Time
-- |
10:00 |
10:05 |
10:10 |


**Step 2 — Fill values for each window**

Values inside each 5-minute window are combined.

**Window 10:00–10:05**

Temperature values:
21.0
21.3

Median:
(21.0 + 21.3) / 2 = 21.15

Humidity values:
45
46

Median:
(45 + 46) / 2 = 45.5

**Window 10:05–10:10**

Temperature values:
21.8
22.0

Median:
21.9

Humidity values:
44
43

Median:
43.5

** Resampled dataset**

Time | temperature | humidity
-- | -- | --
10:00 | 21.15 | 45.5
10:05 | 21.9 | 43.5
10:10 | 21.9 | 43.5

The last value may be forward-filled if no new data arrives




