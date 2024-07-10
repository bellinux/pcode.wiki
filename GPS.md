The GPS component provides functionality to retrieve and monitor geolocation data from the device's GPS.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the GPS object, include it in your project:

```javascript

import GPS from './js/gps.js';
```

### Starting GPS Tracking
To start tracking GPS data:

```javascript
GPS.start();
```

### Handling GPS Data Updates
To handle GPS data updates, set a callback function using the onData method. This callback function will be called with the GPS data whenever it changes:

```javascript
GPS.onData((data) => {
    console.log(`Latitude: ${data.latitude}`);
    console.log(`Longitude: ${data.longitude}`);
    console.log(`Speed: ${data.speed}`);
    console.log(`Accuracy: ${data.accuracy}`);
    console.log(`Altitude: ${data.altitude}`);
});
```

### Stopping GPS Tracking
To stop GPS tracking:

```javascript

GPS.stop();
```


### Example Usage
```javascript

import GPS from './js/gps.js';

GPS.onData((data) => {
    console.log(`Latitude: ${data.latitude}`);
    console.log(`Longitude: ${data.longitude}`);
});

GPS.start();

```









## Python

### Import the Component
To use the GPS object, include it in your project:

```python

from gps import GPS

``` 

### Starting GPS Tracking
To start tracking GPS data:

```python

GPS.start()

```

### Handling GPS Data Updates
To handle GPS data updates, set a callback function using the onData method. This callback function will be called with the GPS data whenever it changes:

```python

def handle_gps_data(data):
    print(f"Latitude: " + str(data.latitude))
    print(f"Longitude: " + str(data.longitude))
    print(f"Speed: " + str(data.speed))
    print(f"Accuracy: " + str(data.accuracy))
    print(f"Altitude: " + str(data.altitude))

GPS.onData(handle_gps_data)

```

### Stopping GPS Tracking
To stop GPS tracking:

```python
GPS.stop()

```


### Example Usage
```python
from gps import GPS

def handle_gps_data(data):
    print(f"Latitude: " + str(data.latitude))
    print(f"Longitude: " + str(data.longitude))

GPS.onData(handle_gps_data)
GPS.start()

```