The VoiceRecognition component provides an interface for integrating speech recognition capabilities into your application.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the VoiceRecognition object, include it in your project:

``` javascript

import VoiceRecognition from './js/voiceRecognition.js';

```


### Starting Voice Recognition
To start voice recognition:

```javascript

VoiceRecognition.start('en-US');
```

### Handling Recognized Data
Set a callback function using the onData method to handle recognized speech:

```javascript

VoiceRecognition.onData((transcript) => {
    console.log(`Recognized Speech: ${transcript}`);
});

```

### Handling Recognition Finish
Set a callback function using the onFinish method to handle the completion of speech recognition:

```javascript

VoiceRecognition.onFinish(() => {
    console.log("Speech recognition finished.");
});

```
### Stopping Voice Recognition

To stop voice recognition:

```javascript

VoiceRecognition.stop();

```


### Example Usage
```javascript

import VoiceRecognition from './js/voiceRecognition.js';

VoiceRecognition.onData((transcript) => {
    console.log(`Recognized Speech: ${transcript}`);
});

VoiceRecognition.start('en-US');
```

## Python
### Import the Component
To use the VoiceRecognition object, include it in your project:

```python

from voiceRecognition import VoiceRecognition

```


### Starting Voice Recognition
To start voice recognition:

```python

VoiceRecognition.start('en-US')

```

### Handling Recognized Data
Set a callback function using the onData method to handle recognized speech:

```python

def handle_recognized_data(transcript):
    print(f"Recognized Speech: {transcript}")

VoiceRecognition.onData(handle_recognized_data)

```

Handling Recognition Finish
Set a callback function using the onFinish method to handle the completion of speech recognition:

```python
def handle_recognition_finish():
    print("Speech recognition finished.")

VoiceRecognition.onFinish(handle_recognition_finish)
```

### Stopping Voice Recognition
To stop voice recognition:

```python
VoiceRecognition.stop()

```


### Example Usage
```python

from voiceRecognition import VoiceRecognition

def handle_recognized_data(transcript):
    print(f"Recognized Speech: {transcript}")

VoiceRecognition.onData(handle_recognized_data)
VoiceRecognition.start('en-US')

```