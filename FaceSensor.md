The FaceSensor component facilitates the detection of faces using the webcam. It captures webcam video, identifies faces, and provides updated data on detected faces (position, features). Users can set callback functions to receive updates on faces and manage the preview display.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the FaceSensor component, include it in your project:

```javascript
import FaceSensor from './js/facesensor.js';
```

### Starting Face Detection
To start detecting faces, call the start method, specifying an optional frequency in milliseconds.

```javascript
FaceSensor.start(200); // generates events every 200 ms

```

### Handling Face Data
To handle face data, set a callback function using the onData method. This function will be called with face data whenever there are updates.

```javascript
FaceSensor.onData((data) => {
    devtools.log("Face Data: ", data); // Open the browser's developer tools to view the logs.
});
```


### Showing Face Preview
To enable the display of detected faces on a canvas, you can add a method to handle the preview. For example:

```javascript
FaceSensor.showPreview({ top: 50, left: 50, width: 640, height: 480 });

```

### Hiding Face Preview
To hide the face preview canvas, you can use a method to do so. For example:

```javascript
FaceSensor.hidePreview();

```

### Flipping the Preview
To flip the preview display (for mirror-like effect), you can use the flip method:

```javascript
FaceSensor.flip(true); // set to true to enable flipping

```

More information:

- [Mediapipe Face Landmark](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker/web_js)
- [Landmark details](https://storage.googleapis.com/mediapipe-assets/documentation/mediapipe_face_landmark_fullsize.png)


## Python

Not available (for now).
