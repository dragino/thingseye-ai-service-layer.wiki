# Devices

The Devices page lists all the devices in your Things Eye tenant.

On the left side bar, click **Devices** menu.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6bbf73c6-16c9-44b8-bf01-2b8a7490e2a6" />

Each device shows its own device information; its current status as **ACTIVE** or **INACTIVE** and whether it is configured or not.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/478add16-f4a1-41cf-a93f-f675cb4b05ec" />


## Configure an device

You should configure a device before using a device to train a ML model. This way you can bind a device to a specific use case (E.g. greenhouse climate anomaly prediction or water motor vibration anomaly detection). The configuration status of the device is displayed as **Not configured yet** or **Configured**.

Let us select Dragino Temperature and Humidity sensor and we assume this sensor is located in a greenhouse.

* Click **Configure** button.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/474c8ac3-3efb-4ba6-9fa5-b90efb86af32" />

The **Configure** page appears.

### 1. Device setup

Fill the following  fields:
* Display name: you can keep the default name or you can overwrite this name.
* Model name: give a meaningful name to identify your model.
* Use case: Select **Greenhouse monitoring** from the list.
* Site timezone: Select the time zone where the device located is.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6ba944be-9715-4d63-a9ae-41bb53f73c51" />

### 2. Training guidance
This is an optional step.

### 3. Telemetry for ML training
This section shows the telemetry keys receiving from the sensor.

* On the left, Select the check boxes to select the telemetry keys that you want to train the ML model.
* On the right, select the check boxes to include rule-based anomaly detection in the model for a specific telemetry key. The ML model then uses both ML-based and rule-based anomaly detection for the selected key. We recommend using both.
* Sensor value: the name of the key receiving from the sensor. Don't change it. I will make it read only later.
* Friendly label: you can use a different label here for the telemetry key
* Unit: Enter the unit of measurement
* Min / Max: Configure min and max values related to your use case.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/b6174fd8-3ea5-4d84-9cfc-349ba31dbcf2" />

After editing the Min / Max / Max sudden change values:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/ea493c50-b9d4-48b8-86fc-613be5facbf9" />


### 4. Admin options / Advanced configuration
Normal users do not need this. Enable it only when you want to edit the full configuration JSON directly.

Click **Save configuration and train model button** to continue training a model.
Or
Click **Save only** button to save the configurations and train a model later,
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/a6702da1-b5d9-48bd-ad68-dcd6ee821d41" />


## Train a model


<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6c29674d-861d-4076-96c1-347be86adc2b" />

