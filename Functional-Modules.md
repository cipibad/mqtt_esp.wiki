* app_main
* app_thermostat
  * build configuration
    * number of thermostats: 0 - 4
    * type: [normal | circuit]
    * sensor type: [local | mqtt | coap]
    * sensor_source: [local_sensor_topic | mqtt_sensor_topic | coap_sensor_resource]
  * runtime configuration(via MQTT cfg topics)
    * mode: [off | heat]
    * target_temperature: float as string
    * tolerance: float as string
  * events(via MQTT evt topics)
    * status: [offline | online]
    * mode: [off | heat]
    * action: [off | idle | heating]
    * current_temperature: float as string
    * target_temperature: float as string
    * tolerance: float as string

