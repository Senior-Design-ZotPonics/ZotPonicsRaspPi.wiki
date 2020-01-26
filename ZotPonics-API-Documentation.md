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
{"controlfactors": 
    [{
        "timestamp":[your_timestamp], 
        "lightstart":[your_lightstart], 
        "lightend":[your_lightend], 
        "humidity":[your_humidity], 
        "temp":[your_temp], 
        "waterfreq":[your_waterfreq], 
        "nutrientratio": [your_nutrientratio], 
        "baselevel":[your_baselevel]
    }]
}
```