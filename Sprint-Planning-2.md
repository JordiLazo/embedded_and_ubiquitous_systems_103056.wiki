Sprint Planning is an event that defines what can be delivered in the upcoming sprint and how that work will be achieved.
## Time frame

|Start date|End date|
|---|---|
|21/10/2022|18/11/2022|

## Sprint team members

| Team member | Role  |  
|---|---|
| Jordi Lazo | Scrum master |
| Didac Colominas | Developer |

## Agenda
* Finish the integration of the MQTT broker with the ESP-32 module.
* Finish the integration of the MQTT broker with the Arduino Nano module.
* Finish the integration of the MQTT broker with the heart rate sensor module.
* Implement the ESP-32 module code with FreeRTOS functions.
* Test and integrate all the components in the MQTT broker and see the results in the ESP-32 module

## Product backlog

| Task  | Team member | Time estimated |
|---|---|---|
| 2.0: Connect and test the ESP-01 module with the MAX30102 heart rate sensor. | Didac Colomines | 2h |
| 2.1: Write the code for the MAX30102 heart rate sensor to publish a topic and send the data through the test.mosquitto.org server to the Plataform IoT. | Didac Colomines | 2h |
| 2.2: Modify the Plataform IoT to adjust to the parameters received by the ESP-01 + MAX30102 heart rate sensor module and check that they are received and stored in a csv file correctly. | Jordi Lazo | 1h |
| 2.3: Connect and test the ESP-01 module with the Arduino Nano 33 BLE. | Didac Colomines | 2h |
| 2.4: Write the code for the ESP-01 + Arduino Nano 33 BLE to publish a topic and send the data through the test.mosquitto.org server to the Plataform IoT. | Didac Colomines | 2h |
| 2.5: Modify the Plataform IoT to adjust to the parameters received by the ESP-01 + Arduino Nano 33 BLE module and check that they are received and stored in a csv file correctly. | Jordi Lazo | 1h |
| 2.6: Connect and test the ESP-32 module with the Servo motor and LCD Screen.| Jordi Lazo | 3h |
| 2.7: Write the code for the ESP-32 + Servo motor + LCD Screen to subscribe a topic and receive the data through the test.mosquitto.org server and send it to the LCD Screen and Servo motor.| Jordi Lazo | 4h |
| 2.8: Adjust the code of the ESP-32 module to integrate it with FreeRTOS functions.| Jordi Lazo | 4h |
| 2.9: Determine and implement the method that we will use to detect if a person is at risk or not due to their movement and heart rate. | Jordi Lazo | 6h |
| 2.10: Write and draft the final documentation and prepare the final power point presentation of the project | Jordi Lazo | 6h |