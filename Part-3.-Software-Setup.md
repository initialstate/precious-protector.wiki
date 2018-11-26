1) Power on your Pi and navigate to the directory of choice. When I created this tutorial, I created a grovepi directory
```
$ cd ~/
$ mkdir grovepi
$ cd grovepi
```

2) Copy the GrovePi PIR Motion Python script at https://github.com/InitialState/precious-protector/blob/master/grovepi_pir.py to a new file.
```
$ nano grovepi_pir.py
copy/paste the code contents of https://github.com/InitialState/precious-protector/blob/master/grovepi_pir.py into nano
```

3) Modify the user settings at the top of this file accordingly
```
# --------- User Settings ---------
# Connect the PIR motion sensor to one of the digital pins (i.e. 2, 3, 4, 7, or 8)
PIR_SENSOR_PIN = 8
ROOM_NAME = "Office"
# Initial State settings
BUCKET_NAME = ROOM_NAME + " Log"
BUCKET_KEY = "pir022016"
ACCESS_KEY = "PLACE YOUR INITIAL STATE ACCESS KEY HERE"
# Set the time between sensor reads
SECONDS_BETWEEN_READS = .2
# ---------------------------------
```

Specifically, you will need to place your Initial State access key (found in your Initial State account settings) in the ACCESS_KEY variable assignment. If you do not do this, your data will not be streamed into your Initial State account, making you very sad and frustrated. 

> Note: You should copy/paste your Initial State ACCESS_KEY if at all possible to avoid any mistakes. Your ACCESS_KEY is case sensitive. 

4) Save and exit
``` 
CTRL+X
Y
```

5) Run this script
```
$ sudo python grovepi_pir.py
```

> Note: If you get an error such as "ImportError:cannot import name grovepi", you may need to run your GrovePi scripts from within the GrovePi python directory. Try the following: 

> $ cd /home/pi/Desktop/GrovePi/Software/Python

> $ cp ~/grovepi/grovepi_pir.py .

> $ sudo python grovepi_pir.py

> Another Note: If you get an error saying "AttributeError: 'module' object has no attribute 'pinMode'", comment out or remove line 17 in the script: #grovepi.pinMode(PIR_SENSOR_PIN,"INPUT")

6) Go to your Initial State account and look for a new bucket called "Office Log" (or whatever your named your ROOM_NAME; you may have to refresh the browser page to see the new bucket). Click on this bucket then click on the Tiles icon.

![PIR Motion Sensor in Tiles](https://github.com/InitialState/precious-protector/wiki/img/pir_tiles.png)

As someone comes within range of the motion sensor, the Office Motion tile will toggle between "inactive" and "active". You can also see this happen on the command prompt where you kicked off your script. To learn more about the many things you can do with Tiles, check out [the Tiles support page](https://support.initialstate.com/hc/en-us/articles/360002665692-Introduction-to-Tiles?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Precious%20Protector%20-%20%5BFUS%5D%20-%20Tiles%20Support).

Click on the Waves icon.

![PIR Motion Sensor in Waves](https://github.com/InitialState/precious-protector/wiki/img/pir_waves.png)

Waves gives you another view of the historical data of your PIR sensor. You can collect statistics and even transform data in Waves. To learn more about the different things you can do with Waves, check out [the Waves support page](https://support.initialstate.com/hc/en-us/articles/360002856752-Introduction-to-Waves?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Precious%20Protector%20-%20%5BFUS%5D%20-%20Waves%20Support).

[<< Part 3: Hardware Setup](Part-3.-Hardware-Setup) - [Part 3: Configure Motion Alerts >>](Part-3.-Configure-Motion-Alerts)