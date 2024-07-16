The `Acceleration` component provides a simple interface for accessing and handling accelerometer data from a device's sensors. It allows setting a callback function to handle accelerometer data.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the `Acceleration` component, you need to include it in your project:

```javascript
import Acceleration from './js/acceleration.js';
```

### Starting the Acceleration component
To start receiving accelerometer data, call the `start` method, with optional frequency in ms. 

```javascript
Acceleration.start(300); //generate events each 300 ms
```

### Handling Acceleration Data
To handle the accelerometer data, set a callback function using the `onData` method. This callback function will be called with the acceleration data whenever it changes.

```javascript

Acceleration.onData((data) => {
    console.log("X: " + data.x + "; Y: " + data.y + "; Z: " + data.z);
});

```











## Python

### Import the Component

To use the `Acceleration` component, you need to include it in your project:

```python
from acceleration import Acceleration
```

### Starting the Acceleration component
To start receiving accelerometer data, call the `start` method, with optional frequency in ms. 

```python
Acceleration.start(300) #generate events each 300 ms
```

### Handling Acceleration Data
To handle the accelerometer data, set a callback function using the `onData` method. This callback function will be called with the acceleration data whenever it changes.

```python

def handle_data(data):
    print("X: " + str(data.x) + "; Y: " + str(data.y) + "; Z: " + str(data.z))

Acceleration.onData(handle_data)

```