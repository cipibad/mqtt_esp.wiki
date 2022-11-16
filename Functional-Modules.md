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
  * thermostat queue
    * incoming queue with all configuration from mqtt + local sensor data + tick
  * relay functional interface (this could be changed)
    * direct call to update_relay_status
  * waterpump queue
    * waterpump operations, unlike relay ones, are taking a lot of time, since we need to do, in sequence
      * enableWaterPupmp: enable motor driver to open valve pin, wait 15 seconds (will autostop sooner if needed), disable motor driver, enable pump relay pin
      * disableWaterPump: disable pump relay pin, wait 15 seconds, enable motor driver to close valve pin, wait 15 seconds disable motor driver
