# GET Request
Calling `[domain name]/recentsensordata` will return:
```
    readings = [
        {
            'lastWateredTimestamp': lastWateredTimestamp,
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
        "timestamp":your_timestamp, 
        "lightstart":your_lightstart, 
        "lightend":your_lightend, 
        "humidity":your_humidity, 
        "temp":your_temp, 
        "waterfreq":your_waterfreq, 
        "nutrientratio": your_nutrientratio, 
        "baselevel":your_baselevel
    }]
}
```

# Database
*Below is the implementation of our SQL database*
![database_relation](https://github.com/Senior-Design-ZotPonics/ZotPonicsRaspPi/blob/master/wiki_content/database_relation.png) 