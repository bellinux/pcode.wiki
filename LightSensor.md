The LightSensor component provides functionality to monitor brightness levels using a camera. It supports setting exposure levels and provides real-time brightness data through a callback function.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the LightSensor component, you need to include it in your project:

```javascript
import LightSensor from './js/lightSensor.js';
```

### Starting the LightSensor
To start monitoring brightness, use the start method. You can specify an optional frequency (in milliseconds) and an optional camera ID.

```javascript
LightSensor.start(200); // Starts with a refresh frequency of 200 ms using camera ID 0
```
You can optionally specify the refresh frequency in milliseconds.


### Setting Exposure
Adjust the exposure of the camera to enhance or reduce brightness detection:

```javascript
LightSensor.setExposure(50); // Sets exposure to 50% (if supported)
```

### Handling Brightness Data
To handle the brightness data, set a callback function using the onData method. This callback function will be called with the brightness value whenever it changes:

```javascript
LightSensor.onData((brightness) => {
    console.log("brightness: " + brightness);
});
```

### Stopping the LightSensor
To stop monitoring and release camera resources:

```javascript
LightSensor.stop();
```


### Showing Video Preview
To enable the display of the video stream, call the showPreview method, specifying the dimensions and position of the canvas.

```javascript
LightSensor.showPreview({ top: 50, left: 50, width: 640, height: 480 });


```

### Hiding Video Preview
To hide the video preview, use the hidePreview method.

```javascript
LightSensor.hidePreview();


```








## Python

### Import the Component
To use the LightSensor component, you need to include it in your project:

```python
from lightSensor import LightSensor

```

### Starting the LightSensor
To start monitoring brightness using the camera:

```python
LightSensor.start(200) # Starts with a refresh frequency of 200 milliseconds
```
You can optionally specify the refresh frequency in milliseconds.


### Setting Exposure
Adjust the exposure of the camera to enhance or reduce brightness detection:

```python
LightSensor.setExposure(50)  # Sets exposure to 50% (if supported)
```

### Handling Brightness Data
To handle the brightness data, set a callback function using the onData method. This callback function will be called with the brightness value whenever it changes:

```python
def handle_brightness(brightness):
    print("brightness:", brightness)

LightSensor.onData(handle_brightness)

```

### Stopping the LightSensor
To stop monitoring and release camera resources:

```python
LightSensor.stop()
```

### Showing Video Preview
To enable the display of the video stream, call the showPreview method, specifying the dimensions and position of the canvas.

```python
LightSensor.showPreview({
    "top": 5,
    "left": 5,
    "width": 640,
    "height": 480
})


```

### Hiding Video Preview
To hide the video preview, use the hidePreview method.

```python
LightSensor.hidePreview()


```
