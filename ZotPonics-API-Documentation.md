# GET Request
Calling `[domain name]/recentsensordata` will return:
```
    readings = [
        {
            'lastWateredTimestamp': [last watered timestamp],
            'timestamp': timestamp,
            'temperature': temperature,
            'humidity': humidity,
            'baseLevel': baseLevel,
            'plantHeight': plantHeight,
            'lightStatus': lightStatus
        },
    ]
```

# PUT Request
Post request can be called on `[domain name]/userControlGrowth` and the json object must be in the following format:
```
{"controlfactors": [{"timestamp":timestamp, "lightstart":lightstart, "lightend":lightend, "humidity":humidity, "temp":temp, "waterfreq":waterfreq, "nutrientratio":nutrientratio, "baselevel":baselevel}]}
```