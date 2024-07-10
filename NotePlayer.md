The NotePlayer component provides a simple interface for playing musical notes, allowing dynamic loading of instrument samples and triggering notes.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the NotePlayer component, include it in your project:

```javascript

import NotePlayer from './js/notePlayer.js';
```

### Creating a NotePlayer Instance
To create a new instance of NotePlayer:

```javascript

const options = {
    A1: "https://tonejs.github.io/audio/casio/A1.mp3",
    // Add more notes as needed
};
const player = new NotePlayer(options);
```

const player = new NotePlayer(options);

Alternatively, you can pass a single URL string as options:

```javascript
const singleNoteUrl = "https://tonejs.github.io/audio/casio/A1.mp3";
const player = new NotePlayer(singleNoteUrl);
```

### Loading the Instrument
The instrument samples are loaded asynchronously.

```javascript

player.onInstrumentLoaded(() => {
    console.log("Instrument loaded successfully.");
});
```

### Playing Notes
To play a note:

```javascript

player.play("A1"); // Play note A1
You can also play notes by frequency:

```

You can also play notes by frequency:
```javascript

player.play(440); // Play middle A

```

### Stopping Playback
To stop the currently playing note:

```javascript
player.stop();
```

### Handling Instrument Loading Completion
To execute code once the instrument has finished loading:

```javascript
player.onInstrumentLoaded(() => {
    console.log("Instrument loaded successfully.");
});
```

### Example Usage
``` javascript


import NotePlayer from './js/notePlayer.js';

const options = {
    A1: "https://tonejs.github.io/audio/casio/A1.mp3",
    B1: "https://tonejs.github.io/audio/casio/B1.mp3",
    // Add more notes as needed
};

const player = new NotePlayer(options);

player.onInstrumentLoaded(() => {
    console.log("Instrument loaded successfully.");
    player.play("A1");
});
```





















## Python

### Import the Component
To use the NotePlayer component, include it in your project:

```python
from noteplayer import NotePlayer
```

### Creating a NotePlayer Instance
To create a new instance of NotePlayer:

```python

options = {
    "A1": "https://tonejs.github.io/audio/casio/A1.mp3",
    # Add more notes as needed
}

player = NotePlayer(options)

```

const player = new NotePlayer(options);

Alternatively, you can pass a single URL string as options:

```python
single_note_url = "https://tonejs.github.io/audio/casio/A1.mp3"
player = NotePlayer(single_note_url)
```

### Loading the Instrument
The instrument samples are loaded asynchronously.

```python

def handle_instrument_loaded():
    print("Instrument loaded successfully.")

player.onInstrumentLoaded(handle_instrument_loaded)
```

### Playing Notes
To play a note:

```python

player.play("A1") # Play note A1
You can also play notes by frequency:


```
You can also play notes by frequency:

```python

player.play(440) # Play middle A

```

### Stopping Playback
To stop the currently playing note:

```python
player.stop();
```

### Handling Instrument Loading Completion
To execute code once the instrument has finished loading:

```python
def handle_instrument_loaded():
    print("Instrument loaded successfully.")

player.onInstrumentLoaded(handle_instrument_loaded)
```

### Example Usage
``` python

from noteplayer import NotePlayer

options = {
    "A1": "https://tonejs.github.io/audio/casio/A1.mp3",
    "B1": "https://tonejs.github.io/audio/casio/B1.mp3",
    # Add more notes as needed
}

player = NotePlayer(options)

def handle_instrument_loaded():
    print("Instrument loaded successfully.")
    player.play("A1")

player.onInstrumentLoaded(handle_instrument_loaded)
```
