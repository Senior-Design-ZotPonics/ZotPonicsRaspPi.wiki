# Pythonanywhere Setup
[Pythonanywhere](https://www.pythonanywhere.com/) is an online service where users can host a python website quickly. 


# Local SQLite Setup
First, make sure that you set up python flask as seen in the [README file](https://github.com/Senior-Design-ZotPonics/ZotPonicsRaspPi/blob/master/README.md#set-up)

Open up the terminal and make sure you are in the `local_version` folder. Run the command `cd local_version' if you aren't in it.

Then in the terminal, run the `ZotPonics_api.py` file: `python ZotPonics_api.py` or in the Debian environment `python3 ZotPonics_api.py`

Your terminal should look something like this:
![run_screenshot](https://github.com/Senior-Design-ZotPonics/ZotPonicsRaspPi/blob/master/wiki_content/flask_api_run.png)

Your domain name is now your machine's ip address. 

# GET Request
*The GET request is used for getting the must recent sensor data collected in the ZotPonics database*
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
*The PUT request is used to post the user's control growth factors inputs into the ZotPonics database*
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
