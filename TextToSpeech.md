The `TextToSpeech` component provides a straightforward interface for converting text to speech.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the TextToSpeech object, include it in your project:

```javascript
import TextToSpeech from './js/textToSpeech.js';
```

### Initializing Voices
The speech synthesis is automatically loaded when the script initializes:

```javascript
TextToSpeech.init();
```

### Playing Text-to-Speech
To convert text to speech and play it:

```javascript

TextToSpeech.play("en", "Hello, world!");
```

You can specify the language and the text to be spoken.

### Stopping Speech
To stop the current speech playback:

```javascript
TextToSpeech.stop();
```

### Handling Speech Completion
To execute code when speech playback ends:

```javascript

TextToSpeech.onTTSEnd(() => {
    console.log("Speech playback ended.");
});
```

### Example Usage

```javascript

import TextToSpeech from './js/textToSpeech.js';

TextToSpeech.onTTSEnd(() => {
    console.log("Speech playback ended.");
});

TextToSpeech.play("en", "Hello, world!");

```












## Python

### Import the Component
To use the TextToSpeech object, include it in your project:

```python
from texttospeech import TextToSpeech
```

### Initializing Voices
The speech synthesis is automatically loaded when the script initializes:

```python
TextToSpeech.init()
```

### Playing Text-to-Speech
To convert text to speech and play it:

```python

TextToSpeech.play("en", "Hello, world!")
```

You can specify the language and the text to be spoken.

### Stopping Speech
To stop the current speech playback:

```python
TextToSpeech.stop()
```

### Handling Speech Completion
To execute code when speech playback ends:

```python

def handle_tts_end():
    print("Speech playback ended.")

TextToSpeech.onTTSEnd(handle_tts_end)

```

### Example Usage

```python

from texttospeech import TextToSpeech

def handle_tts_end():
    print("Speech playback ended.")

TextToSpeech.onTTSEnd(handle_tts_end)

TextToSpeech.play("en", "Hello, world!")

```