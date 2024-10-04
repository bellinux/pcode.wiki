The AudioClassifier component facilitates the detection and classification of audio inputs using the microphone. It captures audio, identifies different sound categories, and provides updated data on detected audio events. Users can set callback functions to receive updates on audio classifications.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the AudioClassifier component, include it in your project:

```javascript
import AudioClassifier from './js/audioClassifier.js';
```

### Starting Audio Detection
To start classifying audio, call the start method.

```javascript
AudioClassifier.start();

```

### Handling Audio Data
To handle audio classification data, set a callback function using the onData method. This function will be called with audio data whenever there are updates.

```javascript
AudioClassifier.onData((data) => {
    devtools.log("Audio Data: ", data); // Open the browser's developer tools to view the logs.
});

```


More information:

- [Mediapipe Audio Classification](https://ai.google.dev/edge/mediapipe/solutions/audio/audio_classifier/web_js)


## Python

Not available (for now).
