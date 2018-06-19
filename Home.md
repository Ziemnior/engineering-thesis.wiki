Things used in this project:
* [kanban board](https://waffle.io/Ziemnior/engineering-thesis)

&nbsp;

**How to run: **
1. connect to gateway
2. setup hostapd (first ``sudo service hostapd stop``, then ``sudo hostapd -d /etc/hostapd/hostapd.conf``) 

   if needed, delete ``/var/ryn/hostapd/wlan0/``

   also, run ``sudo sed -i "s/ssid=.*/ssid=$(hostname)/" /etc/hostapd/hostapd.conf``

3. launch mosquitto server and mosquitto subscription (``mosquito -v``, then ``mosquitto_sub -t '#'``)
4. launch ``collect_data.py`` with ip address like this ``python collect_data.py -u 'http:192.168.1.80:5000/api/post-record'``
5. through gateway, connect to sensor, using ssh(command ``ssh 10.10.10.9``)
6. launch appropriate python file to recieve data from rfid reader
7. on the computer, run flask app

&nbsp;
&nbsp;
&nbsp;
&nbsp;

It's way more convenient to just put all of this above stuff into crontabs, to change devices into plug-and-play ones. Doing that will let you proceed with following procedure:

**How to run, the proper way:**

1. plug gateway to the power source
2. plug sensor to the power source