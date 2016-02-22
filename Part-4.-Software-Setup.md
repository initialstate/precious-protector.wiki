1) Power on your Pi and navigate to the directory of choice. Again, I will use the grovepi directory I created earlier.
```
$ cd ~/
$ cd grovepi
```

2) Copy the GrovePi Ultrasonic Range Finder Python script at https://github.com/InitialState/precious-protector/blob/master/grovepi_usr.py to a new file.
```
$ nano grovepi_usr.py
copy/paste the code contents of https://github.com/InitialState/precious-protector/blob/master/grovepi_usr.py into nano
```

3) Modify the user settings at the top of this file accordingly
```
# --------- User Settings ---------
# Connect the ultrasonic ranger sensor to one of the digital pins (i.e. 2, 3, 4, 7, or 8)
USR_SENSOR_PIN = 4
OBJECT_NAME = "Cookies"
OBJECT_EMOJI_TOKEN = ":cookie:"
# Initial State settings
BUCKET_NAME = OBJECT_NAME + " Log"
BUCKET_KEY = "pir022016"
ACCESS_KEY = "PLACE YOUR INITIAL STATE ACCESS KEY HERE"
# Set the time between sensor reads
SECONDS_BETWEEN_READS = .2
# ---------------------------------
```

Specifically, you will need to place your Initial State access key (found in your Initial State account settings) in the ACCESS_KEY variable assignment. If you do not do this, your data will not be streamed into your Initial State account, making you very sad and frustrated. 

Notice that we will stream to the same BUCKET_KEY as before. This will allow us to stream both the PIR sensor data and the ultrasonic sensor data into the same bucket even if we are running this script on a completely separate device.

> Note: You should copy/paste your Initial State ACCESS_KEY if at all possible to avoid any mistakes. Your ACCESS_KEY is case sensitive. 

4) Save and exit
``` 
CTRL+X
Y
```

5) Run this script
```
$ sudo python grovepi_usr.py
```

> Note: If you get an error such as "ImportError:cannot import name grovepi", you may need to run your GrovePi scripts from within the GrovePi python directory. Try the following: 

> $ cd /home/pi/Desktop/GrovePi/Software/Python

> $ cp ~/grovepi/grovepi_usr.py .

> $ sudo python grovepi_usr.py

6) Go to your Initial State account and look for a bucket called "Office Log" (or whatever your named your ROOM_NAME; you may have to refresh the browser page to see the new bucket). Click on this bucket then click on the Tiles icon.

![PIR Motion Sensor in Tiles](https://github.com/InitialState/precious-protector/wiki/img/pir_tiles.png)

As someone comes within range of the motion sensor, the Office Motion tile will toggle between "inactive" and "active". You can also see this happen on the command prompt where you kicked off your script. To learn more about the many things you can do with Tiles, check out http://support.initialstate.com/knowledgebase/topics/102613-tiles.

Click on the Waves icon.

![PIR Motion Sensor in Waves](https://github.com/InitialState/precious-protector/wiki/img/pir_waves.png)

Waves gives you another view of the historical data of your PIR sensor. You can collect statistics and even transform data in Waves. To learn more about the different things you can do with Waves, check out http://support.initialstate.com/knowledgebase/topics/74567-waves.

[<< Part 4: Hardware Setup](Part-4.-Hardware-Setup) - [Part 4: Configure Proximity Alerts >>](Part-4.-Configure-Proximity-Alerts)