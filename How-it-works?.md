Our app collects Intertial Measurement Unit (IMU) sensor data for the smartphone and used those data to predict the trajectory of the phone in real-time.

An Inertial Measurement Unit (IMU) is a sensor system that measures and reports a device's specific force, angular rate, and sometimes its orientation. To understand how an IMU-based indoor navigation smartphone application works, let's break down the various components and their functionality.

Accelerometer:
The accelerometer measures the acceleration of the smartphone in three dimensions. It can tell whether the phone is moving or stationary, and in which direction it is accelerating. This information is used to estimate the phone's position and velocity.

Gyroscope:
The gyroscope measures the angular rate of the smartphone. It can tell how much the phone is rotating around its x, y, and z-axis. This information is used to estimate the phone's orientation.

Magnetometer:
The magnetometer measures the Earth's magnetic field. It is used to determine the direction of the magnetic north and helps to correct the orientation data obtained from the gyroscope.

Barometer:
The barometer measures the air pressure. It can be used to estimate the altitude of the phone and to determine whether the phone is moving up or down.

Kalman Filter:
A Kalman filter is a mathematical algorithm that combines the measurements from the various sensors to estimate the phone's position, velocity, and orientation. The filter takes into account the uncertainties in the sensor measurements and tries to produce the best estimate possible.

Map:
The indoor navigation smartphone application uses a map of the building to guide the user. The map is usually obtained through a process called mapping, which involves creating a 3D model of the building using laser scanners or other sensors.

Localization:
The process of determining the user's position on the map is called localization. This is done by matching the sensor data obtained from the IMU to the map. The algorithm compares the phone's estimated position and orientation to the map and adjusts it accordingly.

Overall, an IMU-based indoor navigation smartphone application works by collecting data from various sensors, using a Kalman filter to estimate the phone's position and orientation, and matching this data to a map of the building to guide the user.
