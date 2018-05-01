# mosquitto quick start


### Test Command
```
mosquitto_sub -h 10.150.95.83 -t img-inspect
mosquitto_pub -h 10.150.95.83 -t img-inspect -m "hello world"
```

## Python 


### publish
```
import paho.mqtt.client as mqtt
 
def on_connect(client, userdata, flags, rc):
client.subscribe("test")
client.publish("test","python hello")
 
def on_message(client, userdata, msg):
print(msg.topic+" "+str(msg.payload))
 
client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message
 
client.connect("10.150.95.83", 1883, 60)
```

### subscribe
```
import paho.mqtt.client as mqtt
 
def on_connect(client, userdata, flags, rc):
    print("Connected with result code "+str(rc))
    client.subscribe("test")
 
def on_message(client, userdata, msg):
    print(msg.topic+" "+str(msg.payload))
 
client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message
 
client.connect("10.150.95.83", 1883, 60)
 
client.loop_forever()
```

## Java (Android)
>아래 링크를 참고하여 테스트 진행<br />
>https://wildanmsyah.wordpress.com/2017/05/11/mqtt-android-client-tutorial/

