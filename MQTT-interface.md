The firmware supports connecting to a hardcoded mqtt broker using MQTT over SSL.

* Generic topic format
  * `<device_type>/<clientid>/<action_type>/<action>/<service>/[service_id]`
    * `<device_type>` specifies the group of devices and should be used to identify the supported services. For example, `sonoffb` is used for SOnOff Basic switch and supports one relay, ota, etc.
    * `<clientid>` is mqtt client id, a unique for the device
    * `<action_type>` specified action type, one of `[evt|est|cfg|cmd]`
      * `<evt>` is sent right after mqtt connection and when specific event occurs, it could happen due to a command (relay switch change) or other trigger (sensor temperature change, etc). 
      * `<cmd>` messages are sent to immediately trigger an action or set a configuration, feedback is received via evt messages
    * `<action>` is a specific action like state, onTimeout, etc. 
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
        topic: <device_type>/<clientid>/evt/state/available;
        qos: 1;
        retain: 1;
        msg: "offline";
    }
    ```
    * right after connection, the device publishes his state using a message similar to `lwt`, in a way that another mqtt client can subscribe to topic `<device_type>/<clientid>/evt/connection/state` to know the device state:
    ```
    {
      topic: <device_type>/<clientid>/evt/connection/state;
      qos: 1;
      retain: 1;
      msg: "online"
    }
    ```
    * right after connection, the device publishes his details:
    ```
    {
      topic: <device_type>/<clientid>/evt/version/firmware;
      qos: 1;
      retain: 1;
      msg:"<fw_version>";
    }
    ```
* relay control
    * relays are configured in using `make menuconfig` and specifying number of relays(max 4) and GPIO port for for each of them
    * relay status for all relays is published right after MQTT connection
    * device subscribes to `<device_type>/<clientid>/cmd/state/relay/<id>` topic for relays control. Expected payload format is `"on"|"off"`;
    * relay status evt message:
    ```
    {
      topic: <device_type>/<clientid>/evt/state/relay/<id>;
      qos: 1;
      retain: 1;
      msg: "on"|"off";
    }
    ```
    * device also subscribes to `<device_type>/<clientid>/cmd/timeout/relay/<id>` topic for relays control. Expected payload format is:
    ```
       <timeout>; //max seconds for on state (optional defense for accidental change to on, 0 to disable)

    ```
    * relay timeout evt message:
    ```
    {
      topic: <device_type>/<clientid>/evt/timeout/relay/<id>;
      qos: 1;
      retain: 1;
      msg: <seconds>;
    }
* scheduler control
    * there are maximum 8 scheduling slots
    * in order to allow schedulers configuration, MQTT client from device subscribes to  `<device_type>/<clientid>/cfg/scheduler/<id>` topic and expects the following message format:
    ```
    {
      ts: <timestamp>; //time when specified action should happen in UNIX time, GMT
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
* thermostat - becomes double thermostat + optimizer based on circuit temp
  * This is the room thermostat 
    * device subscribes to `<device_type>/<clientid>/cmd/mode/thermostat`, accepted values: `"heat"|"off"`;
    * status published on `<device_type>/<clientid>/evt/mode/thermostat`, accepted values: `"heat"|"off"`;
    * device subscribes to `<device_type>/<clientid>/cmd/temp/thermostat`, accepted values: temperature value;
    * status published on `<device_type>/<clientid>/evt/temp/thermostat`, accepted values:  temperature value;

    * current temperature published on `<device_type>/<clientid>/evt/ctemp/thermostat`, accepted values: temperature value;
    * action status published on `<device_type>/<clientid>/evt/action/thermostat`, accepted values: `"idle
heating"|"off"`;

    * temperature tolerance cmd device subscribes to `<device_type>/<clientid>/cfg/tolerance/thermostat`, accepted values: temperature value;
    * temperature tolerance status published on `<device_type>/<clientid>/est/tolerance/thermostat`, accepted values:  temperature value;

  * This is the cycle duration thermostat optimization (future)
    * temperature cmd device subscribes to `<device_type>/<clientid>/cfg/mode/cdothermostat`, accepted values: `"on"|"off"`; (future)
    * temperature status published on `<device_type>/<clientid>/est/mode/cdothermostat`, accepted values: `"on"|"off"`; (future)
    * temperature cmd device subscribes to `<device_type>/<clientid>/cfg/min_duration/cdothermostat`, accepted values: temperature value; (future)
    * temperature status published on `<device_type>/<clientid>/est/min_cduration/cdothermostat`, accepted values:  temperature value; (future)

  * This is the circuit temperature  thermostat optimization
    * temperature cmd device subscribes to `<device_type>/<clientid>/cfg/mode/ctothermostat`, accepted values: `"on"|"off"`;
    * temperature status published on `<device_type>/<clientid>/est/mode/ctothermostat`, accepted values: `"on"|"off"`;
    * (optimizer) circuit low limit device subscribes to `<device_type>/<clientid>/cmd/low_temp/ctothermostat`, accepted values: temperature value;
    * (optimizer) circuit low limit status published on `<device_type>/<clientid>/evt/low_temp/ctothermostat`, accepted values:  temperature value;
    * (optimizer) circuit temperature published on `<device_type>/<clientid>/evt/clow_temp/ctothermostat`, accepted values:  temperature value;

  * This is the water thermostat 
    * device subscribes to `<device_type>/<clientid>/cmd/mode/wthermostat`, accepted values: `"heat"|"off"`;
    * status published on `<device_type>/<clientid>/evt/mode/wthermostat`, accepted values: `"heat"|"off"`;
    * device subscribes to `<device_type>/<clientid>/cmd/temp/wthermostat`, accepted values: temperature value;
    * status published on `<device_type>/<clientid>/evt/temp/wthermostat`, accepted values:  temperature value;

    * current temperature published on `<device_type>/<clientid>/evt/ctemp/wthermostat`, accepted values: temperature value;
    * action status published on `<device_type>/<clientid>/evt/action/wthermostat`, accepted values: `"idle
heating"|"off"`;

    * temperature tolerance cmd device subscribes to `<device_type>/<clientid>/cfg/tolerance/wthermostat`, accepted values: temperature value;
    * temperature tolerance status published on `<device_type>/<clientid>/est/tolerance/wthermostat`, accepted values:  temperature value;