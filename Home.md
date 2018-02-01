# Welcome to the brians-joy wiki!

## Reference
- [Pro Micro Hook Up Guide](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide)
- [Joystick Library](https://github.com/MHeironimus/ArduinoJoystickLibrary/blob/master/README.md)
- [Arduino as a game controller/joystick](http://www.instructables.com/id/Arduino-LeonardoMicro-as-Game-ControllerJoystick/)
- [Installing Additional Arduino Libraries](https://www.arduino.cc/en/Guide/Libraries)
- [Types of Joysticks](http://www.ctielectronics.com/Potentiometer-Hall-Effect-Inductive-Joystick-Background.php)



## Test results

Uploaded brians-joy.ino to the promicro. Connected a 100kOhm pot to A3.  Enabled the sketch by grounding A0. It will blink when enabled.  Also, slowed down the sketch for testing it using a `delay()`.

On my Mac, created a [virtualenv](http://www.pythonforbeginners.com/basics/how-to-use-python-virtualenv) and pip installed pygame.  Executed brians_joy_reader.py to read the state of the promicro joystick.
. 

### 1. Ranging the x-axis pot from end-to-end:

output from brians-joy.ino (arduino serial monitor):
```
analog(14) --> setXAxis(-124)
+
analog(14) --> setXAxis(-124)
+
analog(14) --> setXAxis(-124)
+
analog(14) --> setXAxis(-124)
+
analog(150) --> setXAxis(-90)
+
analog(215) --> setXAxis(-74)
+
analog(338) --> setXAxis(-44)
+
analog(437) --> setXAxis(-19)
+
analog(537) --> setXAxis(6)
+
analog(581) --> setXAxis(17)
+
analog(625) --> setXAxis(28)
+
analog(702) --> setXAxis(47)
+
analog(779) --> setXAxis(66)
+
analog(799) --> setXAxis(71)
+
analog(917) --> setXAxis(100)
+
analog(1023) --> setXAxis(127)
```

output from brians_joy_reader.py (laptop):
```
(gamer) ╭─ohlemacher@pluto.usma.ibm.com ~/Documents/Arduino/brians-joy  ‹master*›
╰─➤  ./brians_joy_reader.py
1 joystick(s) detected!
Joystick 0 name: SparkFun Pro Micro
<Event(1-ActiveEvent {'gain': 0, 'state': 1})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': -0.9763786736655782})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 1, 'value': -1.000030518509476})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': -0.5590685750907926})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': -0.1260109256263924})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': -0.13388470107119968})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.03933835871456038})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.11807611316263314})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.23618274483474228})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.3542893765068514})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.4487746818445387})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.5983764152958769})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.7322305978576006})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 0.8818323313089389})>
<Event(7-JoyAxisMotion {'joy': 0, 'axis': 0, 'value': 1.0})>
```