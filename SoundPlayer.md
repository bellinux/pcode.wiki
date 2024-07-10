The `SoundPlayer` component provides a convenient interface for playing audio files, specifically supporting .mp3 format URLs. It includes methods for playing, pausing, stopping, adjusting volume, and enabling loop playback.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the `SoundPlayer` component, you need to include it in your project:

```javascript
import SoundPlayer from './js/soundPlayer.js';
```

### Playing Audio
To play an audio file from a URL, use the `play` method. Specify the URL and optionally set loop to true for continuous playback.

```javascript
const player = new SoundPlayer();
player.play('https://www.w3schools.com/html/horse.mp3', true);
```

### Pausing and Stopping Audio
Pause and stop currently playing audio using the `pause` and `stop` methods, respectively.

```javascript
player.pause();
player.stop();

```


### Adjusting Volume
Adjust the volume of the audio using the `setVolume` method. The volume value should be between 0 and 100.

```javascript

player.setVolume(50); // Set volume to 50%
```

### Setting Loop Playback
Enable or disable loop playback using the `setLoop` method.

```javascript
player.setLoop(true); // Enable loop playback

```








## Python

### Import the Component

To use the `SoundPlayer` component, you need to include it in your project:

```python
from soundPlayer import SoundPlayer
```

### Playing Audio
To play an audio file from a URL, use the `play` method. Specify the URL and optionally set loop to true for continuous playback.

```python
player = SoundPlayer()
player.play('https://www.w3schools.com/html/horse.mp3', loop=True)
```

### Pausing and Stopping Audio
Pause and stop currently playing audio using the `pause` and `stop` methods, respectively.

```python
player.pause()
player.stop()

```


### Adjusting Volume
Adjust the volume of the audio using the `setVolume` method. The volume value should be between 0 and 100.

```python

player.setVolume(50)  # Set volume to 50%
```

### Setting Loop Playback
Enable or disable loop playback using the `setLoop` method.

```python
player.setLoop(True)  # Enable loop playback

```
