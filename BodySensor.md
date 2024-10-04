The BodySensor component facilitates the detection of human bodies using the webcam. It captures webcam video, identifies body landmarks, and provides updated data on detected bodies (position, features). Users can set callback functions to receive updates on bodies and manage the preview display.


- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the BodySensor component, include it in your project:

```javascript
import BodySensor from './js/bodySensor.js';
```

### Starting Body Detection
To start detecting bodies, call the start method, specifying an optional frequency in milliseconds.

```javascript
BodySensor.start(200); // generates events every 200 ms

```

### Handling Body Data
To handle body data, set a callback function using the onData method. This function will be called with body data whenever there are updates.

```javascript
BodySensor.onData((data) => {
    devtools.log("Body Data: ", data); // Open the browser's developer tools to view the logs.
});
```


### Showing Body Preview
To enable the display of detected bodies on a canvas, you can add a method to handle the preview. For example:

```javascript
BodySensor.showPreview({ top: 50, left: 50, width: 640, height: 480 });

```

### Hiding Body Preview
To hide the body preview canvas, you can use a method to do so. For example:

```javascript
BodySensor.hidePreview();

```

### Flipping the Preview
To flip the preview display (for mirror-like effect), you can use the flip method:

```javascript
BodySensor.flip(true); // set to true to enable flipping

```

More information:

- [Mediapipe Body Landmark](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker/web_js)
- [Landmark details](https://ai.google.dev/static/mediapipe/images/solutions/pose_landmarks_index.png)


## Python

Not available (for now).
