The `TextInput` component provides a flexible and customizable text input interface. It allows setting various properties like placeholder, default text, editable state, and style. It also supports handling text input events through a callback function.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the TextInput component, you need to include it in your project:

```javascript
import TextInput from './js/textInput.js';
```

### Creating a TextInput Component
To create a TextInput component, instantiate it with the desired configuration options.

```javascript
const textInput = new TextInput({
    placeholder: 'Enter your message...',
    defaultText: '',
    editable: true,
    style: {
        backgroundColor: 'lightyellow',
        border: '1px solid black'
    },
    onInput: (text) => {
        console.log(`Text Input: ${text}`);
    }
});

```

### Setting Properties
You can set various properties of the TextInput component after creation.

```javascript
//Set Text
textInput.setText('New text content');

//Set Editable
textInput.setEditable(false); // Makes the text input read-only

//Set Placeholder
textInput.setPlaceholder('New placeholder text');

//Set Position
textInput.setPosition('100px', '50px');

//Set Style
textInput.setStyle({
    backgroundColor: 'lightblue',
    color: 'darkblue'
});

```

### Handling Text Input
To handle the text input event, set a callback function using the onInput method. This callback function will be called with the text content whenever it changes.

```javascript

textInput.onInput((text) => {
    console.log(`Updated Text: ${text}`);
});

```

### Getting Text
To retrieve the current text content of the TextInput component, use the getText method.

```javascript
const currentText = textInput.getText();
console.log(`Current Text: ${currentText}`);
```

### Removing the TextInput Component
To remove the TextInput component from the document, use the remove method.

```javascript
textInput.remove();
```

## Python
### Import the Component
To use the TextInput component, you need to include it in your project:

```python

from textInput import TextInput
````

### Creating a TextInput Component
To create a TextInput component, instantiate it with the desired configuration options.

```python

text_input = TextInput({
    'placeholder': 'Enter your message...',
    'defaultText': '',
    'editable': True,
    'style': {
        'backgroundColor': 'lightyellow',
        'border': '1px solid black'
    },
    'onInput': lambda text: print(f"Text Input: {text}")
})

```

### Setting Properties
You can set various properties of the TextInput component after creation.

```python

#Set Text
text_input.setText('New text content')

#Set Editable
text_input.setEditable(False) # Makes the text input read-only

#Set Placeholder
text_input.setPlaceholder('New placeholder text')

#Set Position
text_input.setPosition('100px', '50px')

#Set Style
text_input.setStyle({
    'backgroundColor': 'lightblue',
    'color': 'darkblue'
})
```

### Handling Text Input
To handle the text input event, set a callback function using the onInput method. This callback function will be called with the text content whenever it changes.

```python
text_input.onInput(lambda text: print(f"Updated Text: {text}"))
```

### Getting Text
To retrieve the current text content of the TextInput component, use the getText method.

```python
current_text = text_input.getText()
print(f"Current Text: {current_text}")
```

### Removing the TextInput Component
To remove the TextInput component from the document, use the remove method.

```python
text_input.remove()

```