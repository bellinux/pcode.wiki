The `Button` component creates a customizable button element with event listeners for both touch and mouse events. This component allows you to easily create, style, and manage buttons in your applications.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component

To use the `Button` component, you need to import it in your project.

```javascript
import Button from './js/button.js';

```

### Creating a Button
To create a button, instantiate the Button class with an options object. You can specify the text, event handlers, and styles.

```javascript
const button = new Button({
    text: 'Click Me',
    onPressed: () => console.log('Button pressed'),
    onRelease: () => console.log('Button released'),
    style: {
        backgroundColor: 'blue',
        color: 'white',
        padding: '10px 20px'
    }
});

```

### Setting Button Text

To set the text of the button after it has been created, use the `setText` method.

```javascript
button.setText('New Text');
```


### Setting Button Position
To set the position of the button, use the `setPosition` method.

```javascript
button.setPosition('100px', '50px');
```

### Customizing Button Style
To customize the style of the button, use the `setStyle` method. Pass an object with the desired CSS properties.

```javascript

button.setStyle({
    backgroundColor: 'green',
    borderRadius: '5px'
});
```

### Handling Button Events
To handle button press and release events, use the `onPressed` and `onRelease` methods to set the respective callbacks.

```javascript
button.onPressed(() => console.log('Button pressed again'));
button.onRelease(() => console.log('Button released again'));
```

### Removing the Button
To remove the button from the document, use the `remove` method.

```javascript
button.remove();
```



















## Python

### Import the Component

To use the `Button` component, you need to import it in your project.

```python
from button import Button;

```

### Creating a Button
To create a button, instantiate the Button class with an options object. You can specify the text, event handlers, and styles.

```python
config = {
    "text": "Click Me",
    "onPressed": lambda: print("Button pressed"),
    "onRelease": lambda: print("Button released"),
    "style": {
        "backgroundColor": "blue",
        "color": "white",
        "padding": "10px 20px"
    }
}

button = Button(config)

```

### Setting Button Text

To set the text of the button after it has been created, use the `setText` method.

```python
button.setText('New Text')
```


### Setting Button Position
To set the position of the button, use the `setPosition` method.

```python
button.setPosition('100px', '50px');
```

### Customizing Button Style
To customize the style of the button, use the `setStyle` method. Pass an object with the desired CSS properties.

```python

button.setStyle({
    "backgroundColor": "green",
    "borderRadius": "5px"
})

```

### Handling Button Events
To handle button press and release events, use the `onPressed` and `onRelease` methods to set the respective callbacks.

```python
button.onPressed(lambda: print("Button pressed again"))
button.onRelease(lambda: print("Button released again"))
```

### Removing the Button
To remove the button from the document, use the `remove` method.

```python
button.remove();
```

