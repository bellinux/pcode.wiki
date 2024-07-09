The CameraMovement component facilitates camera-based motion detection. It captures webcam input, and calculates motion direction and magnitude. Users can set a callback function to receive motion data updates.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the CameraMovement component, include it in your project:

```javascript
import CameraMovement from './js/cameraMovement.js';
```

### Starting Camera Movement Detection
To start detecting camera movements and calculating optical flow, call the `start` method.

```javascript
CameraMovement.start();
```

### Handling Motion Data
To handle motion data, set a callback function using the `onData` method. This callback function will be called with the motion data whenever it changes.

```javascript
CameraMovement.onData((data) => {
    console.log(`Direction: ${data.direction} degrees`);
    console.log(`Magnitude: ${data.magnitude}`);
});
```







## Python

### Import the Component

To use the CameraMovement component, include it in your project:

```python
from cameraMovement import CameraMovement
```

### Starting Camera Movement Detection
To start detecting camera movements and calculating optical flow, call the `start` method.

```javascript
CameraMovement.start()
```

### Handling Motion Data
To handle motion data, set a callback function using the `onData` method. This callback function will be called with the motion data whenever it changes.

```python
def handle_data(data):
    print(f"Direction: {data['direction']} degrees")
    print(f"Magnitude: {data['magnitude']}")

CameraMovement.onData(handle_data)
```

