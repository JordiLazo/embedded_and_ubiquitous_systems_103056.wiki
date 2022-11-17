The purpose of the Sprint Review is to inspect the outcome of the Sprint and determine future
adaptations. 
## Review date
| Date |
|---|
| 18/11/2022 |

## Sprint team members
| Team member | Role |  
|---|---|
| Jordi Lazo | Scrum master |
| Didac Colominas | Developer |

## Product backlog completed
| Task  | Team member | Completed | Estimated time | Time logged |
|---|---|---|---|---|
| 2.0: Connect and test the ESP-01 module with the MAX30102 heart rate sensor. | Didac Colomines | Yes | 2h | 2h|
| 2.1: Write the code for the MAX30102 heart rate sensor to publish a topic and send the data through the test.mosquitto.org server to the MQTT broker. | Didac Colominas | Yes | 4h | 3h |
| 2.2: Modify the MQTT server to adjust to the parameters received by the ESP-01 + MAX30102 heart rate sensor module and check that they are received and stored in a csv file correctly. | Jordi Lazo | Yes | 1h | 1h |
| 2.3: Connect and test the ESP-01 module with the Arduino Nano 33 BLE. | Didac Colomines | Yes | No | 2h | 0h |
| 2.4: Write the code for the ESP-01 + Arduino Nano 33 BLE to publish a topic and send the data through the test.mosquitto.org server to the MQTT broker. | Didac Colomines | No| 2h | 0h |
| 2.5: Modify the MQTT server to adjust to the parameters received by the ESP-01 + Arduino Nano 33 BLE module and check that they are received and stored in a csv file correctly. | Jordi Lazo | No | 1h | 0h |
| 2.6: Connect and test the ESP-32 module with the Servo motor and LCD Screen.| Jordi Lazo | Yes | 3h | 3h |
| 2.7: Write the code for the ESP-32 + Servo motor + LCD Screen to subscribe a topic and receive the data through the test.mosquitto.org server to the LCD Screen and Servo motor.| Jordi Lazo | Yes | 4h | 4h |
| 2.8: Adjust the code of the ESP-32 module to integrate it with FreeRTOS functions.| Jordi Lazo | No | 6h | 0h |
| 2.10: Modify the MQTT server to adjust to the parameters received by the ESP-01 + MAX30102 heart rate sensor module and check that they are received and stored in a csv file correctly.| Jordi Lazo | 4h |

## Time logged
| Total time expected | Total time logged |  
|---|---|
| 11h | 8h |

## Feedback
* We are working great as a team.
* We have completed all the tasks we purposed on the sprint planning 1 successfully.
* It took us less time to fulfill all the product backlogs than we expected.
* We are working coordinately and distribute the work perfectly.


## What to do next
* We are going to connect and configure the ESP-01. 
* We are going to create a set up the server to manage all the devices in the same network.
* We will connect and configure the accelerometer.
* We will set up the RTOS with our devices.
* We will try to finish the semester project by the end of the sprint review 2.
