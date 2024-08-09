When using Node-RED, you have to install Node-RED first, sure…

You can download the software for free here: https://nodered.org/

It is up to you which hardware you want to use.
There are several options, such as using a Raspberry Pi or a simple Notebook.

The installation methods are also described on the above mentioned website.


**Note**: The standard port, which is used to access you Node-RED environment is “1880”. You need to change this port to the port “80”. This is necessary, because the “real” Shelly3EM communicates via this port and also the request (done by the Stromwächter) are performed using the port 80. This cannot be changed (by us).

**So it is mandatory to change the standard port of Node-RED to 80!**

Once you have the software installed and running, you can import the code “CODE.JSON” into Node-RED.

Now you have to change and adapt the settings, according to your needs and values.

You have to change/define the following:
+ MQTT server (IP)
+ MQTT port
+ MQTT username
+ MQTT password

Next, you have to define the MQTT topics, according to your values.
+ MQTT_topic_for_voltage_L1
+ MQTT_topic_for_voltage_L2
+ MQTT_topic_for_voltage_L3

+ MQTT_topic_for_current_L1
+ MQTT_topic_for_current_L2
+ MQTT_topic_for_current_L3

+ MQTT_topic_for_power_L1
+ MQTT_topic_for_power_L2
+ MQTT_topic_for_power_L3

+ MQTT_topic_for_pf_L1
+ MQTT_topic_for_pf_L2
+ MQTT_topic_for_pf_L3

After all changes have been done, to not forget to “deploy” your code.

That’s all.
You should be able to install and use your Stromwächter, using the IP of the hardware, where the Node-RED code is running.

Have fun :-)
