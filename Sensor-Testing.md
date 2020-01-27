This repository gets you started with how to test each sensor.
- [Fans](#fans)
- [Lights](#lights)
- [Pump](#pump)
- [Servos](#servos-for-the-vent-flaps)
- [Temperature and Humidity Sensor](#temperature-and-humidity-sensor-DHT11)
- [Ultrasonic Sensor](#ultrasonic-sensor)
# Fans
Connect the fan wires to the Raspberry Pi:
- GND -> GND
- Vcc -> 5V
- Signal -> GPIO 26

Run `fanTest.py`
```
python3 fanTest.py
```

# Lights
Connect the lights to the Raspberry Pi:
- GND -> GND
- Vcc -> 5V
- Signal -> GPIO 5

Run `lightsTest.py`
```
python3 lightsTest.py
```

# Pump
Connect the pump to the Raspberry Pi:
- GND -> GND
- Vcc -> 5V
- Signal -> GPIO 6

Run `pumpTest.py` 
```
python3 pumpTest.py
```

# Servos (for the vent flaps)
Connect the servos to the Raspberry Pi:
- GND -> GND
- Vcc -> 5V
- Signal -> GPIO 25
Run `servoTest.py` 
```
python3 servoTest.py
```

# Temperature and Humidity Sensor (DHT11)
Connect the the Temperature and Humidity sensor to the Raspberry Pi:
- GND -> GND
- Vcc -> 5V
- Signal -> GPIO 4

Run `TempHumidTest.py` 
```
python3 TempHumidTest.py
```

# Ultrasonic Sensor 
Connect the Ultrasonic Sensor to the Raspberry Pi
- GND -> GND
- Vcc -> 5V
- Trig -> 23
- Echo -> 24

Run `ultrasonicTest.py`
```
python3 ultrasonicTest.py
```



