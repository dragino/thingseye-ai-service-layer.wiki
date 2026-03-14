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

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/d33d48b3-f390-4c18-9256-414ffe740c9e" />

### Sampling

**Resample:** Select the resample interval from the drop-down list.
Telemetry data is aligned to fixed intervals (Eg:5-minute) so that values from different timestamps can be analyzed together in a consistent time grid.

**Include per-device columns (for debugging):**
The default selection is 'No'. When enabled (Yes), the dataset also shows the individual values from each device in separate columns, in addition to the final combined signal. This helps verify which device produced which value and identify potential sensor issues. 

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/cbd73fa5-541b-4e5c-a85d-8d3444566d8b" />

### Feature set
You must select at least one feature form the features list. To enable a feature, you have to select at least one telemetry key before that. Features that don’t match your selected telemetry keys are disabled.
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/d4727fca-9f9e-4493-ae05-f1c268262325" />




