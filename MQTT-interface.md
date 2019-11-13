The firmware supports connecting to a hardcoded mqtt broker using MQTT over SSL.

* Generic topic format
  * `<device_type>/<clientid>/<action>/<service>/[service_id]`
    * `<device_type>` specifies the group of devices and should be used to identify the supported services. For example, `sonoffb` is used for SOnOff Basic switch and supports one relay, ota, etc.
    * `<clientid>` is mqtt client id, a unique for the device
    * `<action>` specified action and id one of `[evt|est|cfg|cmd]`
      * `<evt>` is sent when specific event occurs, it could happen due to a command (relay switch change) or other trigger (sensor temperature change, etc). Event data is not normally persistent.
      * `<est>` is sent right after mqtt connection and should be persistent message describing the device state and configuration. It consists of persistent data that is changed using cfg messages
      * `<cfg>` message updates specific configuration parameters (timeouts, schedules, etc)
      * `<cmd>` messages are sent to immediately trigger an action, feedback is received via evt messages
    * `<service>` is a specific services supported and can be one of ota/scheduler/relay/thermostat/ops
    * `<service_id>` is a specific service id for services supporting multiple instances (relay/scheduler)

* Connection set-up:
    * ESP device MQTT client connects to MQTT broker using the following message:
    ```
    {
      username: <xxxx>;
      password: <xxxx>;
      server: <xxxx>;
      port: <xxxx>;
      clientid: <username>;
      keepalive: 30;
      lwt: {
        topic: <device_type>/<clientid>/evt/connection;
        qos: 1;
        retain: 1;
        msg: {
          state: disconnected;
        }
    }
    ```
    * right after connection, the device publishes his state using a message similar to `lwt`, in a way that another mqtt client can subscribe to topic `<device_type>/<clientid>/evt/connection` to know the device state:
    ```
    {
      topic: <device_type>/<clientid>/evt/connection;
      qos: 1;
      retain: 1;
      msg: {
        state: connected;
        v: <fw_version>; //set in app_mqtt.c
        connect_reason: <connect reason>; //read by esp_reset_reason() at startup or 33 for MQTT disconnect  
      }
    }
    ```
* relay control
    * relays are configured in using `make menuconfig` and specifying number of relays(max 4) and GPIO port for for each of them
    * relay status for all relays is published right after MQTT connection
    * relay status message:
    ```
    {
      topic: <device_type>/<clientid>/evt/relay/<id>;
      qos: 1;
      retain: 1;
      msg: {
        state: 0|1; //0 is off, 1 is on
        onTimeout: <timeout>; //max seconds for on state (optional defense for accidental change to on, 0 means disabled)  
      }
    }
    ```
    * device subscribes to `<device_type>/<clientid>/cmd/relay/<id>` topic for relays control. Expected payload format is:
    ```
    {
      state: 0|1; //0 is off, 1 is on
    }
    ```
    * device also subscribes to `<device_type>/<clientid>/cfg/relay/<id>` topic for relays control. Expected payload format is:
    ```
    {
      onTimeout: <timeout>; //max seconds for on state (optional defense for accidental change to on, 0 to disable)
    }
    ```
* scheduler control
    * there are maximum 8 scheduling slots
    * in order to allow schedulers configuration, MQTT client from device subscribes to  `<device_type>/<clientid>/cfg/scheduler/<id>` topic and expects the following message format:
    ```
    {
      ts: <timestamp>; //time when specified action should happen in UNIX time
      aid: <actionID>; //currently allowed values: 1 for relay action
      data: {
        relayId: <n>; the ID of the relay to control;
        relayState: <0|1>; at specified timestamp, the state of the relay <relayId> will change his state to <relayState>  
     }
      
    }
    ```
* OTA
    * OTA command TBC
    * OTA status TBC
* thermostat
    * TBC