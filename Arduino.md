The `Arduino` component provides an interface for connecting to and communicating with an Arduino device via WebUSB. It allows setting callback functions to handle incoming data, as well as sending commands to control the Arduino's pins.

- [JavaScript](#javascript)
- [Python](#python)

## JavaScript

### Import the Component
To use the Arduino component, you need to include it in your project:

```javascript
import Arduino from './js/arduino.js';
```

### Starting the Arduino Component
To start connecting to an Arduino device, call the start method. This will display a popup for the user to confirm the connection.

```javascript
Arduino.start();
```

### Handling Arduino Data
To handle data received from the Arduino, set a callback function using the onData method. This callback function will be called with the data whenever it is received.

```javascript
Arduino.onData((data) => {
    console.log('Received data:', data);
});

```
It receives data from a0, a1, a2 and d7, d8, d9.

### Sending Commands to Arduino
You can send various commands to the Arduino to control its pins.

#### Digital Write
To set the value of a digital pin:

```javascript
Arduino.digitalWrite({ pin: 3, value: 1 }); // Sets pin 3 to HIGH
```

Valid pins are 3, 11 and 13.

#### Analog Write
To set the value of an analog pin:

```javascript
Arduino.analogWrite({ pin: 3, value: 128 }); // Sets pin 3 to a PWM value of 128
```

Valid pins are 3, 11 and 13.

#### Servo Write
To set the value of a servo motor connected to pin 5 or 6:

```javascript
Arduino.servoWrite({ pin: 5, value: 500 }); // Sets servo on pin 5 to 500 (see writeMicroseconds)
//https://www.arduino.cc/reference/en/libraries/servo/writemicroseconds/

```

#### Continuous Servo Write
To set the value of a continuous servo motor connected to pin 5 or 6:

```javascript
Arduino.contServoWrite({ pin: 5, value: 500 }); // Sets servo on pin 5 to 500 (see writeMicroseconds)
//https://www.arduino.cc/reference/en/libraries/servo/writemicroseconds/

```

### Usage Example

```javascript
import Button from './js/button.js';
import Arduino from './js/arduino.js';

Arduino.start();
Arduino.onData((data) => {
    console.log('Received data:', data);
});

let myButton = new Button();

myButton.onPressed(function(){
  Arduino.digitalWrite({ pin: 13, value: 1 }); // Sets pin 13 to HIGH
})

myButton.onRelease(function(){
  Arduino.digitalWrite({ pin: 13, value: 0 }); // Sets pin 13 to LOW
})
```





## Python
### Import the Component
To use the Arduino component, you need to include it in your project:

```python

from arduino import Arduino
```

### Starting the Arduino Component
To start connecting to an Arduino device, call the start method.

```python
Arduino.start()
```

### Handling Arduino Data
To handle data received from the Arduino, set a callback function using the onData method. This callback function will be called with the data whenever it is received.

```python

def handle_data(data):
    print('Received data:', data.a0) # Displaying data from a0 pin

Arduino.onData(handle_data)

```
It receives data from a0, a1, a2 and d7, d8, d9.

### Sending Commands to Arduino
You can send various commands to the Arduino to control its pins.

#### Digital Write
To set the value of a digital pin:

```python
Arduino.digitalWrite({ 'pin': 3, 'value': 1 }) # Sets pin 3 to HIGH
```
Valid pins are 3, 11 and 13.

#### Analog Write
To set the value of an analog pin:

```python
Arduino.analogWrite({ 'pin': 3, 'value': 128 }) # Sets pin 3 to a PWM value of 128
```

Valid pins are 3, 11 and 13.

#### Servo Write
To set the value of a servo motor connected to pin 5 or 6:

```python
Arduino.servoWrite({ 'pin': 5, 'value': 500 }) # Sets servo on pin 5 to 500 (see writeMicroseconds)
# https://www.arduino.cc/reference/en/libraries/servo/writemicroseconds/
```

#### Continuous Servo Write
To set the value of a continuous servo motor connected to pin 5 or 6:

```python
Arduino.contServoWrite({ 'pin': 5, 'value': 500 }) # Sets servo on pin 5 to 500 (see writeMicroseconds)
# https://www.arduino.cc/reference/en/libraries/servo/writemicroseconds/
```

### Usage Example
```python
from button import Button
from arduino import Arduino

Arduino.start()

def handle_data(data):
    print('Received data:', data.a0) # Displaying data from a0 pin

Arduino.onData(handle_data)

myButton = Button();

def prs(e):
   Arduino.digitalWrite({ "pin": 13, "value": 1 }); # Sets pin 13 to HIGH

myButton.onPressed(prs)


def rls(e):
   Arduino.digitalWrite({ "pin": 13, "value": 0 }); # Sets pin 13 to LOW

myButton.onRelease(rls)
```