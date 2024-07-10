The Haptic component provides methods to handle device vibration.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the Haptic object, include it in your project:

```javascript

import Haptic from './js/haptic.js';

```

### Starting Haptic Feedback
To initiate haptic feedback, display a confirmation popup and start vibration upon user confirmation:

```javascript

Haptic.start();
```

### Vibrate with Custom Patterns
To vibrate the device with a custom vibration pattern:

```javascript
// Vibrate with a pattern of 200ms on, 100ms off, 200ms on
Haptic.vibrate([200, 100, 200]);

```


### Usage Example
```javascript

import Haptic from './js/haptic.js';
import Button from './js/button.js';

Haptic.start();

const button = new Button();
button.onPressed(() => {
  Haptic.vibrate([200, 100, 200]);
});
```





## Python
### Import the Component
To use the Haptic component, include it in your project:

```python
from haptic import Haptic

``` 

### Starting Haptic Feedback
To initiate haptic feedback, display a confirmation popup and start vibration upon user confirmation:

```python
Haptic.start()

```

### Vibrate with Custom Patterns
To vibrate the device with a custom vibration pattern:

```python
# Vibrate with a pattern of 200ms on, 100ms off, 200ms on
Haptic.vibrate([200, 100, 200])

```

### Usage Example
```python

from haptic import Haptic 
from button import Button

Haptic.start();

button = Button()

def vibr():
  Haptic.vibrate([200, 100, 200]);


button.onPressed(vibr)
```