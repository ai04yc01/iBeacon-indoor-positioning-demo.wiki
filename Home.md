Welcome to the iBeacon-indoor-positioning-demo wiki!

Learning from the exercise:

About Mosquitto:
1. No need to use mosquitto-auth-plug
2. Removing 127.0.0.1 on port 9001 allows accessing from other IP in the network

About Sketches:
1. Looks like MQTT_MAX_PACKET_SIZE in PubSubClient.h could not be overridden by the definition in ESP32_station.ino. Had to change the one in PubSubClient.h for getting successful PUB Result = 1.

About Dashboard:
1. If there are tons of BLE devices in the environment, the dashboard server rendered almost unusable.