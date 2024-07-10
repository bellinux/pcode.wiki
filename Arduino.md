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


### Sending Commands to Arduino
You can send various commands to the Arduino to control its pins.

#### Digital Write
To set the value of a digital pin:

```javascript
Arduino.digitalWrite({ pin: 3, value: 1 }); // Sets pin 3 to HIGH
```

#### Analog Write
To set the value of an analog pin:

javascript
Copy code
Arduino.analogWrite({ pin: 3, value: 128 }); // Sets pin 3 to a PWM value of 128
Servo Write
To set the value of a servo motor connected to pin 5 or 6:

javascript
Copy code
Arduino.servoWrite({ pin: 5, value: 90 }); // Sets servo on pin 5 to 90 degrees
Internal Methods
Sending Data
The send method sends a message to the Arduino.

javascript
Copy code
Arduino.send({ device: 'exampleDevice', command: 'exampleCommand' });
Example Usage
javascript
Copy code
import Arduino from './js/arduino.js';

Arduino.start().then(() => {
    console.log('Arduino connected');

    Arduino.onData((data) => {
        console.log('Received data:', data);
    });

    Arduino.onReceiveError((error) => {
        console.error('Receive error:', error);
    });

    Arduino.digitalWrite({ pin: 3, value: 1 });
}).catch(error => {
    console.error('Error connecting to Arduino:', error);
});
Python
Import the Component
To use the Arduino component, you need to include it in your project:

python
Copy code
from arduino import Arduino
Starting the Arduino Component
To start connecting to an Arduino device, call the start method.

python
Copy code
Arduino.start()
Handling Arduino Data
To handle data received from the Arduino, set a callback function using the onData method. This callback function will be called with the data whenever it is received.

python
Copy code
def handle_data(data):
    print('Received data:', data)

Arduino.onData(handle_data)
Sending Commands to Arduino
You can send various commands to the Arduino to control its pins.

Digital Write
To set the value of a digital pin:

python
Copy code
Arduino.digitalWrite({ 'pin': 3, 'value': 1 }) # Sets pin 3 to HIGH
Analog Write
To set the value of an analog pin:

python
Copy code
Arduino.analogWrite({ 'pin': 3, 'value': 128 }) # Sets pin 3 to a PWM value of 128
Servo Write
To set the value of a servo motor connected to pin 5 or 6:

python
Copy code
Arduino.servoWrite({ 'pin': 5, 'value': 90 }) # Sets servo on pin 5 to 90 degrees
Example Usage
python
Copy code
from arduino import Arduino

def handle_data(data):
    print('Received data:', data)

Arduino.start()
Arduino.onData(handle_data)
Arduino.digitalWrite({ 'pin': 3, 'value': 1 })