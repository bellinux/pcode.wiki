The Orientation component provides a simple interface for accessing and handling orientation data from a device's sensors. It allows setting a callback function to handle orientation data.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the Orientation object, you need to include it in your project:

```javascript
import Orientation from './js/orientation.js';
```

### Starting the Orientation component
To start receiving orientation data, call the start method, with optional frequency in ms. 


```javascript
Orientation.start(300); //generate events each 300 ms
```

### Handling Orientation Data
To handle the orientation data, set a callback function using the `onData` method. This callback function will be called with the orientation data whenever it changes.

```javascript

Orientation.onData((data) => {
    console.log("Horizontal: " + data.horizontal + "; Vertical: " + data.vertical + " HorizontalContinuous: " + data.horizontalContinuous + "; VerticalContinuous: " + data.verticalContinuous);
});

```











## Python

### Import the Component

To use the Orientation component, you need to include it in your project:

```python
from orientation import Orientation
```

### Starting the Orientation component
To start receiving orientation data, call the start method, with optional frequency in ms. 

```python
Orientation.start(300) #generate events each 300 ms
```

### Handling Orientation Data
To handle the orientation data, set a callback function using the `onData` method. This callback function will be called with the orientation data whenever it changes.

```python

def handle_data(data):
    print("Horizontal:", data.horizontal, "Vertical:", data.vertical, "HorizontalContinuous:", data.horizontalContinuous, "VerticalContinuous:", data.verticalContinuous)

Orientation.onData(handle_data)

```