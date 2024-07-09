The Inclination component provides a simple interface for accessing and handling inclination data from a device's sensors. It allows setting a callback function to handle inclination data.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the `Inclination` object, you need to include it in your project:

```javascript
import Inclination from './js/inclination.js';
```

### Starting the Inclination component
To start receiving inclination data, call the `start` method. 

```javascript
Inclination.start();
```

### Handling Inclination Data
To handle the inclination data, set a callback function using the `onData` method. This callback function will be called with the inclination data whenever it changes.

```javascript

Inclination.onData((data) => {
    console.log(`Inclination X: ${data.x}`);
    console.log(`Inclination Y: ${data.y}`);
    console.log(`Inclination Z: ${data.z}`);
});

```











## Python

### Import the Component

To use the `Inclination` object, you need to include it in your project:

```python
from inclination import Inclination
```

### Starting the Inclination component
To start receiving inclination data, call the `start` method. 

```python
Inclination.start()
```

### Handling Inclination Data
To handle the inclination data, set a callback function using the `onData` method. This callback function will be called with the inclination data whenever it changes.

```python

def handle_data(data):
    print(f"Inclination X: {data['x']}")
    print(f"Inclination Y: {data['y']}")
    print(f"Inclination Z: {data['z']}")

Inclination.onData(handle_data)

```