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

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/55009edf-f6d9-473b-9105-a9b9d74224e1" />

### 2. Training guidance
This is an optional step.

### 3. Telemetry for ML training
This section allows you to select the telemetry keys for the training template. We will select **Humidity (Hum_SHT)** and **Temperature  (TempC_SHT)**.

* On the left, Select the check boxes to select the telemetry keys that you want to train the ML model.
* On the right, select the check boxes to include rule-based anomaly detection in the model for a specific telemetry key. The ML model then uses both ML-based and rule-based anomaly detection for the selected key. We recommend using both.
* Sensor value: the name of the key receiving from the sensor. Don't change it. I will make it read only later.
* Friendly label: you can use a different label here for the telemetry key
* Unit: Enter the unit of measurement
* Min / Max: Configure min and max values related to your use case.

After editing the Min / Max / Max sudden change values:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/3a2e20eb-364a-415a-9270-43f279476b21" />

### 4. Admin options / Advanced configuration
Normal users do not need this. Enable it only when you want to edit the full configuration JSON directly.

Click **Save configuration and train model button** to continue training a model.
Or
Click **Save only** button to save the configurations and train a model later,
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/a6702da1-b5d9-48bd-ad68-dcd6ee821d41" />


## Train a model

In this page you can select what telemetry keys you need to train the ML model. Just select the keys. In this example, we have selected both the Temperature and the Humidity.


<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/5bd3acc2-398d-4d87-a686-9c73de9f7862" />

Then select the time range. In this example we have selected a month period. Larger range is better. This will help ML model to learn the data patterns more accurately. 

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/c1db4a48-3f20-4c9d-86f4-9c9a6cbff3d3" />

The click on the **Preview training data** button.

## Preview Training data

This page shows the data ready for training. The system automatically clean the data before showing on this page. So you don't need to worry about and missing data form the sensors.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/d75880e6-2011-4bab-87ec-b0e556027f00" />

However, in this page you can remove some data which is automatically flagged by the AI insight layer as anomaly based one the **Rule profile warnings**. Just de-select the check box to remove the data from training dada set.

OK - Good for training
WARNING - you can remove this record or if you think you can train the model with that record, you can still keep it.

Click on the **Train model with selected rows** button.


<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/600e5ffa-3e2f-41f3-a57b-c9a7d7ed5f22" />


## Training complete page

Once the training is completed the trained model is shown on the **Training complete** page.

There are two useful buttons:

* Train another model: you can train another model using the same device
* View saved  models: you can view all the saved models for your tenant

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/602a190e-bb21-45bf-a16e-9cb8d099a30b" />


## Saved models

This page lists all the models you have trained. The top one is the latest model.

* Click on the **Predict** button to start prediction.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/1de9a03b-6c25-42ed-945b-6a3959b4fb8c" />


## Run Prediction

* Time range - Select the prediction time range. The default is 24 hours.
* Click **Run prediction** button

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/33d587ce-d1ba-43cb-b523-516d3f1f8840" />


## Prediction Result

This page shows the prediction results for a specific period of time.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6b0d0694-8841-4776-b6f3-97283aa50e73" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/d563dc9b-a85b-4950-9c5a-0a6dabc4b3db" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/1abffa7c-a682-4c1d-ba3a-58afbd22569a" />


## Live Prediction


Click on the **Live Prediction** button to view the live prediction data for  newly coming telemetry keys. You can start and Stop the live prediction at any time.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/f8790496-2850-46c3-aab0-f8a9121588ef" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/15817c1c-1e0a-43a9-a4ae-090ea0f64622" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/2a95af2e-9535-4096-92a6-bb2028897f0c" />


