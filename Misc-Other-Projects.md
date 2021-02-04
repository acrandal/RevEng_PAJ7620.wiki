Reference for other projects with drivers, use cases, and notes

***

DFRobot Driver: [https://github.com/DFRobot/DFRobot_Gesture](https://github.com/DFRobot/DFRobot_Gesture)

* Uses a C++ object, but only barely
* "Driver" is little more than some sugar on a couple of I2C calls and a raw bit decoder on gestures

***

This project howto controls an RGB matrix with the DFRobot gesture sensor
* DFRobot_Gesture.h

[https://create.arduino.cc/projecthub/H0meMadeGarbage/led-controlled-by-3d-gesture-sensor-60ab8a?ref=similar&ref_id=163801&offset=5](https://create.arduino.cc/projecthub/H0meMadeGarbage/led-controlled-by-3d-gesture-sensor-60ab8a?ref=similar&ref_id=163801&offset=5)

***

Tasmota IoT/MQTT driver/bridge
* They use cursor mode for "corner mode" and "PIN mode"
* proximity mode for a distance estimation
* forked from Seeed, but *heavily* modified (just like ours)
[https://tasmota.github.io/docs/PAJ7620/](https://tasmota.github.io/docs/PAJ7620/)

***

Project Hub project driving an LCD with gesture strings
* Uses a different breakout board than ours
* Mentions "near" and "far" modes!
`Near, which is on 5-15 cm distance with 60° angle`
`Far, on 15-30 cm distance with 30° angle`
* Uses the Seeed driver

[https://create.arduino.cc/projecthub/SurtrTech/hand-gesture-recognition-sensor-paj7620-9be62f](https://create.arduino.cc/projecthub/SurtrTech/hand-gesture-recognition-sensor-paj7620-9be62f)

***

