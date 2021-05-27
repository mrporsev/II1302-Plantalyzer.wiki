## Goals
As a Minimal Viable Product, the Plantalyzer web app should let the user log into and manage their own account, the user should be able to add a sensor to their account and the user should be able to select one of the sensors already added in order to get information about the current status of the plant.

## Functional Requirements
Functional Requirements are described as Use Cases, providing a visible and clear functionality for the user. More Use Cases than those listed below will be added in the future.

1. The user should be able to log into their account. **Implemented**
2. The user should be able to add a new sensor to their account. Doing so will add the new sensor to the list of sensors that are already associated with this account. The user should be able to give this new sensor a name to differentiate this sensor from other sensors in the user's account. The user can also select a plant category for this sensor to be able to better determine what measured data values correspond to a desirable living situation for the plant. A user should only be able to add a sensor if they can submit the verification details for that sensor. **Partially implemented**
3. The user should be able to read sensor data. The user should be able to log into their account, choose one associated sensor, and reach the Sensor Details page for that sensor. **Implemented**
4. The user should be able to rename a sensor, change the plant category tracked. **Partially implemented**
5. The user should be able to access general information about how the application works, how the sensor functions, how user data is stored, what sensor values are normal for specific plant categories, and how to make the best use out of a Plantalyzer sensor. **Implemented**
6. If a sensor has a plant category associated, the measured data should be compared with what range of values is suitable for that category. If the measured data is outside the optimal range, an alert should be raised. **Not implemented**

![Use Cases for Plantalyzer](https://github.com/mrporsev/II1302/blob/main/wiki-images/UseCaseDiagram.png)


## Non Functional Requirements
Non functional requirements will better the user experience, but not in ways that might be visible to the user.
* Since it's difficult to simulate real time data updates, the sensor data page will either fetch data through an API when a user clicks a button to fetch the newest data, or update the displayed data upon loading or refreshing the page.
* Some delay in fetching data is tolerable at the prototype stage of the product.
* The sensor data should consist of four different data points: soil moisture, air humidity, temperature and brightness/light level.
* Measuring units: soil moisture and light levels should be measured on a relative scale of 1 to 10, with 1 being the lowest and 10 being the highest. Temperature will be measured in Celsius and air humidity as a percentage of maximum saturation.
* Plant categories should be stored in a database in such manner that they can be accessed both by the information page showing this type of information, and by the sensor logic.
* Text materials produced in order to fulfill Use Case 5 need to be grammatically correct and written in a way that is informative but not too formal.

## Addendum
The requirements outlined above are subject to possible future change and describe what we want to accomplish with Plantalyzer in the near future.
Further requirements may be added throughout the development process.