The `NoiseSensor` component provides functionality for noise detection. It captures audio from the microphone, computes the amplitude of the audio signal, and provides callbacks with noise intensity updates.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the `NoiseSensor` object, include it in your project:

```javascript
import NoiseSensor from './js/noiseSensor.js';
```

### Starting Noise Detection
To start detecting noise levels, call the `start` method, with optional frequency in ms. 

```javascript
NoiseSensor.start(300) //generate events each 300 ms
```

### Handling Noise Data
To handle noise data updates, set a callback function using the `onData` method. This callback function will be called with the noise intensity whenever it changes.

```javascript
NoiseSensor.onData((intensity) => {
    console.log("Noise intensity: " + intensity);
});
``` 

### Stopping Noise Detection
To stop noise detection and release resources, call the `stop` method.

```javascript
NoiseSensor.stop();
```










## Python


### Import the Component

To use the `NoiseSensor` object, include it in your project:

```python
from noiseSensor import NoiseSensor
```

### Starting Noise Detection
To start detecting noise levels, call the `start` method, with optional frequency in ms. 

```python
NoiseSensor.start(300) #generate events each 300 ms
```

### Handling Noise Data
To handle noise data updates, set a callback function using the `onData` method. This callback function will be called with the noise intensity whenever it changes.

```python
def handle_noise_data(intensity):
    print("Noise intensity: " + str(intensity))

NoiseSensor.onData(handle_noise_data)
``` 

### Stopping Noise Detection
To stop noise detection and release resources, call the `stop` method.

```python
NoiseSensor.stop()
```

