The HandSensor component facilitates the detection of hands using the webcam. It captures webcam video, identifies hand landmarks, and provides updated data on detected hands (position, gestures). Users can set callback functions to receive updates on hands and manage the preview display.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the HandSensor component, include it in your project:

```javascript
import HandSensor from './js/handSensor.js';
```

### Starting Hand Detection
To start detecting hands, call the start method, specifying an optional frequency in milliseconds.

```javascript
HandSensor.start(200); // generates events every 200 ms

```

### Handling Hand Data
To handle hand data, set a callback function using the onData method. This function will be called with hand data whenever there are updates.

```javascript
HandSensor.onData((data) => {
    devtools.log("Hand Data: ", data); // Open the browser's developer tools to view the logs.
});
```


### Showing Hand Preview
To enable the display of detected hands on a canvas, you can add a method to handle the preview. For example:

```javascript
HandSensor.showPreview({ top: 50, left: 50, width: 640, height: 480 });

```

### Hiding Hand Preview
To hide the hand preview canvas, you can use a method to do so. For example:

```javascript
HandSensor.hidePreview();

```

### Flipping the Preview
To flip the preview display (for mirror-like effect), you can use the flip method:

```javascript
HandSensor.flip(true); // set to true to enable flipping

```

More information:

- [Mediapipe Gesture Recognizer](https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer)
- [Mediapipe Gesture/Hand additional details](https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer/web_js)
- [Landmark details](https://ai.google.dev/static/edge/mediapipe/images/solutions/hand-landmarks.png)


## Python

Not available (for now).
