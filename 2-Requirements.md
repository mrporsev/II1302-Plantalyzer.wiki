## Goals
With the Plantalyzer Web App our project aims to give plant owners a better understanding of the environment of a potted plant. Through data visualization, an easy to use interface and some other small features even a person who accidentally kills any potted plant within a week can gain valuable insights on the living conditions of their potted plants and take steps to make life better for their plant, and life better for themself as well.

We will not create a physical sensor - sensor data will be simulated. 

As a Minimal Viable Product, the Plantalyzer web app should let users log into and manage their own account, the user should be able to add a sensor to their account and access the data.

## Functional Requirements
Functional Requirements are described as Use Cases, providing a visible and clear functionality for the user. More Use Cases than those listed below will be added in the future.

1. The user should be able to log into their account.
2. The user should be able to associate a sensor to their account (not yet implemented). Doing so will add the new sensor to the list of sensors that are already associated with/monitored by this account.
3. Read sensor data. The user should be able to log into their account, choose one associated sensor, and reach the Sensor Details page for that sensor. This is where the data collected by the sensor is visualized in detail. Doing this will help the user make more informed decisions on how to care for the plant and understand how the plant is doing.
4. The user should be able to access general information about how the webpage works, how the sensor functions, how user data is stored, basic plant care for some common categories of house plants and how to make the best use out of a Plantalyzer sensor.
5. Depending on what category of plant a sensor is monitoring, the sensor should raise an alert if the measured data is higher or lower than what is recommended for that plant category. This should help the user adjust the conditions for the plant by moving it closer to a light source, or giving it more or less water.

![Some basic Use Cases](https://github.com/mrporsev/II1302/blob/main/wiki-images/Ska%CC%88rmavbild%202021-05-04%20kl.%2010.12.02.png)


## Non Functional Requirements
Non functional requirements will better the user experience, but not in ways that might be visible to the user.
* Since it's difficult to simulate real time data updates, the sensor data page will have a button to fetch data (or rather, generate randomized data) for the data visualization.
* If we can manage to incorporate an IoT hub to serve as the sensor simulation, data processing will be done in the hub.
* The sensor data should consist of four different data points: soil moisture, air humidity, temperature and brightness/light level.
* Measuring units: soil moisture and light levels should be measured on a relative scale of 1 to 10, with 1 being the lowest and 10 being the highest. Temperature will be measured in Celsius and air humidity as a percentage of maximum saturation.

## Addendum
The requirements outlined above are subject to possible future change and describe what we want to accomplish with Plantalyzer in the near future.
Further requirements may be added throughout the development process.