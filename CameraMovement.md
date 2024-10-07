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
To start detecting camera movements and calculating optical flow, call the `start` method. You can specify an optional frequency (in milliseconds) and an optional camera ID.

```javascript
CameraMovement.start(300); //generate events each 300 ms; 0 is the webcam id
```

### Handling Motion Data
To handle motion data, set a callback function using the `onData` method. This callback function will be called with the motion data whenever it changes.

```javascript
CameraMovement.onData((data) => {
    console.log("Direction: " +data.direction + "; Magnitude: "+ data.magnitude);
});
```




### Showing Video Preview
To enable the display of the video stream, call the showPreview method, specifying the dimensions and position of the canvas.

```javascript
CameraMovement.showPreview({ top: 50, left: 50, width: 640, height: 480 });


```

### Hiding Video Preview
To hide the video preview, use the hidePreview method.

```javascript
CameraMovement.hidePreview();


```







## Python

### Import the Component

To use the CameraMovement component, include it in your project:

```python
from cameraMovement import CameraMovement
```

### Starting Camera Movement Detection
To start detecting camera movements and calculating optical flow, call the `start` method. You can specify an optional frequency (in milliseconds) and an optional camera ID.

```python
CameraMovement.start(300) #generate events each 300 ms; 0 is the webcam id
```

### Handling Motion Data
To handle motion data, set a callback function using the `onData` method. This callback function will be called with the motion data whenever it changes.

```python
def handle_data(data):
    print("Direction:", data.direction, "Magnitude:", data.magnitude)

CameraMovement.onData(handle_data)
```
### Showing Video Preview
To enable the display of the video stream, call the showPreview method, specifying the dimensions and position of the canvas.

```python
CameraMovement.showPreview({
    "top": 5,
    "left": 5,
    "width": 640,
    "height": 480
})


```

### Hiding Video Preview
To hide the video preview, use the hidePreview method.

```python
CameraMovement.hidePreview()


```

