Welcome to the MQTT wiki!

 The code in Node JS is presently deployed in https://evening-lake-60281.herokuapp.com <br>
 The broker used for the MQTT publish/ subscribe system is mosquitto. Check https://mosquitto.org <br>
 The mosquitto broker is presently deployed in hc.iandwe.in
 
 To install this program on to your local server use ````npm install ```` ````node index.js```` <br>
 You should get a message saying ````Server set up on Port 3000````.<br> Then you're good to go.

***
The server takes a post request from an android/ iOS app. <br>
The post request passes JSON data to this app. <br>
The JSON data is of the following structure <br>
````{ 
"deviceNum" = "1",
 "command" = "on"
}````
The JSON data is then parsed and published to the broker i.e <br> mosquitto to the topic ````device/control````
The topic is then updated with the updated parameters. <br>
Then a message is sent to all devices subscribed to the same topic i.e. they are notified of all changes regarding the switch state.
***


Courtesy - vinceelizaga.com/mobile-relay/
