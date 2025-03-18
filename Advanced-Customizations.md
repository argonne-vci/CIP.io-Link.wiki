# Advanced CIP.io-Link Customizations

You may wish to add your own functionality or alter some of CIP.io-Link's behavior. This document will guide you through some of the more advanced customizations that are possible.

This wiki documentation assumes you are familiar with such things as Node-Red flow editing. It is not the intenstion of this document to be a programming tutorial. Edit or adding fucntionality to CIP.io-Link will require some programming knowledge.

You can get to the Node-Red editor by pointing your browser at:

```html
http://<host ip address>:1880
```

### Architecture

CIP.io-Link primarily consists of a container environment running Node-Red, a Node.js based flow editor, and a collection of Node-Red plugins. Other containers in the system are a time-series database (InfluxDB2), an in memory database (Redis/Valkey), a graphical presentation app (Grafana), and a light weight MQTT broker (Mosquitto) used to publish and subscribe to messages. The Node-Red flows are the primary interface to the EVSEs and the other containers.

[[images/CL_CIPio_Arch.png]]

The CIP.io-Link setup/install collects information from the user regarding preferred user and password, CSMS port and path, etc. Those values are passed to the Node-Red container via environment variables. Most of the configuration nodes for various nodes such as the MQTT node or InfluxDB node allow credentials for connecting to their services via those environment variable. This allows the user to change the credentials without having to edit the Node-Red flows.

For example, when configuring the MQTT server node, the credentials for the user and password are picked up by the environment variables `CIPIO_USER` and `CIPIO_PW`. The user can change the MQTT server credentials by changing the environment variables and restarting the Node-Red container. However, it is recommended that you just use the already defined servers such as "CIPio MQTT Broker" and InfluxDB "cipio.link", etc.

Refer to the Node-Red documentation regarding using environment variable in place string and other parameters.

[[images/CL_MQTT_Broker_Security.png]]

You can find the environment variables passed into the Node-Red container by examining the "compose.yaml" file in the root of the CIP.io-Link folder

## Adding Node-Red Flows

In order to keep your local customization of CPI.io-Link separate from official repository updates, CIP.io-Link utilizes a 3rd party Node-Red plugin called [Flow Manager](https://www.npmjs.com/package/node-red-contrib-flow-manager). Flow manager breaks up the usual monolithic `flows.json` file into individual flow files that can be easily managed and updated.

All CIP.io-Link flows are stored in the `flows` subdirectory in the node-red folder. By convention, the flow names that belong to CIP.io-Link all are prefixed with **"CL_"**. For example, most of the CIP.io-Link dashboard pages have their own flow in Node-Red, so the Home tab/page is in a flow named **"CL_Home"**, and the settings page in a flow named **"CL_Settings"**. Flow Manager produces separate .json files for each flow, so **CL_Home.json** and **CL_Settings.json**. If you are adding additional flows to the node-red project:

- Do not edit any of the CL_ flows that come with CIP.io-Link if possible
- Create new flows, possibly with a different flow prefix such as "MY_flow1", etc.
- Always make backups of your custom flows prior to updating CIP.io-Link to a new release

CIP.io-Link also "locks" all of its flows in the Node-Red editor to prevent accidental editing. If you need to edit or view the context of a flow, you can unlock it by . This will allow you to edit the flow, but you will need to re-lock it after editing.

[[images/CL_NR_Unlock.png]]

### Global Context

There are several Node-Red global context that you can take advantage of in your flows. The following is a list of current global context items that are set either for configuration purposes, or to track connected EVSE, etc.

| Context Name | purpose |
| ------------ | ------- |
| CSMS:Sessions | a collection of currently active sessions/transactions |
| CSMS:EVSEs | An array of configured EVSEs |
| CSMS:Tags | A array of objects representing the current TagIDs configured |
| SITE:LoadLimit | The value from settings representing the user defined load limit |
| CSMS:BannerURL | path or URL of the displayed banner on the home page |
| CSMS:HeartbeatInterval | settings defined heartbeat interval |
| CSMS:MVSampleInterval | settings defined Meter Value Sample Interval |
| CSMS:ShowBanner | settings defined show/hide home page banner (true/false) |
| CSMS:ShowMap | settings defined show/hide home page map (true/false) |
| CSMS:ShowMeters | settings defined show/hide Meters tab (true/false) |
| CSMS:Req_Map | javascript Map of OCPP Request function overrides |

## Overriding OCPP Requests from the EVSEs

There are a series of "Requests" that an EVSE can send to the CSMS. Some are simple, some more complicated. Each "Request" requires and answer back from the CSMS in the way of a "Response". CIP.io-Link has a default response for each of these requests, meaning you unless you want to handle them in a custom manner, you do not need to do anything.

For example, the EVSE will periodically send in a "Heartbeat" request, letting the CSMS know that the EVSE is still "alive" and communicating with the CMSM. In response to a "Heartbeat" request, the CSMS will send back a reply (or response) that lets the EVSE know it got the request, plus a timestamp that the EVSE can use to synchronize its system time with the CSMS.

If you wish to handle the "Heartbeat" request yourself, you need to let the CSMS know you are overriding the default response. You do this by adding an entry to the `CSMS:Req_Map` global context. The `CSMS:Req_Map` is a JavaScript Map object that contains the request name as the key and the name of the Node-Red `Link-In` node to handle the request as the value.

Here is example of overriding the `Heartbeat` request:

First, you will want to `inject` the name of the `Link-In` node and key request name you are overriding into the context menu. You can do this by adding a `function` node to the flow and adding the following code:

```javascript
let reqMap = global.get("CSMS:Req_Map");

reqMap.set("Heartbeat", "My_HB")

global.set("CSMS:Req_Map", reqMap);
```

[[images/CL_NR_JS_Update_Req_Map.png]]

Make sure you trigger or call this function node at some point in order to update the `CMSM:Req_Map`. You can do this by adding a `inject` node to the flow and setting it to trigger the function node at startup.

The following is a set of flows, including the above mentioned nodes to update `CSMS:Req_Map` that will override the `Heartbeat` request. Notice that `Link-In` node prior to the `Heartbeat Change` node has the name `My_HB` which corrosponds to the value in the `CSMS:Req_Map` global context.

[[images/CL_NR_Override_HB.png]]

Note that the `Link-Out` node MUST be set to mode "Return to calling node" in order for the CSMS to work properly. This is the case for any of the overrides you wish to do.

[[images/CL_NR_HB_Override_Link_Out.png]]

So, basically, a `Request Override` consists of the following:

- Add the target `Link-In` name and overridden function to the global `CSMS:Req_Map`
- Start your flow with the named `Link-In` node
- Add your custom code in the middle
- End your custom flow with a `Link-Out` node set to mode `Return to calling node`

### List of OCPP Request that you can override

| command |
| ------- |
| Heartbeat |
| Authorize |
| BootNotification |
| StatusNotification |
| StartTransaction |
| StopTransaction |
| MeterValues |
| DiagnosticsStatusNotification |
| FirmwareStatusNotification |
| DataTransfer |

In addition, if you wish to override just the built in "Smart Charge Management" algorithm, you and override "SCM".

### Example JSON Heartbeat override flows

The following is the exported JSON for the Heartbeat example given above that can be imported into a new flow.

```javascript
[
    {
        "id": "f17dfa020227a2b2",
        "type": "function",
        "z": "b1b7a058b11c0e42",
        "name": "Update Request Map",
        "func": "let x = global.get(\"CSMS:Req_Map\")\n\nx.set(\"Heartbeat\", \"My_HB\")\nglobal.set(\"CSMS:Req_Map\",x)\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 260,
        "y": 80,
        "wires": [
            []
        ]
    },
    {
        "id": "ce765a8efc824240",
        "type": "inject",
        "z": "b1b7a058b11c0e42",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": true,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 115,
        "y": 80,
        "wires": [
            [
                "f17dfa020227a2b2"
            ]
        ],
        "l": false
    },
    {
        "id": "08e2245402d1c22d",
        "type": "link in",
        "z": "b1b7a058b11c0e42",
        "name": "My_HB",
        "links": [],
        "x": 115,
        "y": 160,
        "wires": [
            [
                "1cb993c798e9d469"
            ]
        ]
    },
    {
        "id": "563a5df628249ea4",
        "type": "link out",
        "z": "b1b7a058b11c0e42",
        "name": "link out 38",
        "mode": "return",
        "links": [],
        "x": 385,
        "y": 160,
        "wires": []
    },
    {
        "id": "d0442b95274fec7a",
        "type": "debug",
        "z": "b1b7a058b11c0e42",
        "name": "debug 1",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "statusVal": "",
        "statusType": "auto",
        "x": 420,
        "y": 200,
        "wires": []
    },
    {
        "id": "1cb993c798e9d469",
        "type": "change",
        "z": "b1b7a058b11c0e42",
        "name": "Heartbeat",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "{}",
                "tot": "json"
            },
            {
                "t": "set",
                "p": "payload.currentTime",
                "pt": "msg",
                "to": "$now()",
                "tot": "jsonata"
            },
            {
                "t": "set",
                "p": "ack",
                "pt": "msg",
                "to": "true",
                "tot": "bool"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 240,
        "y": 160,
        "wires": [
            [
                "563a5df628249ea4",
                "d0442b95274fec7a"
            ]
        ]
    }
]
```

### More Examples

It may be a good idea to take a look at the example flows at the bottom of the `CL_CSMS_Logic` flow tab to get an idea of some of the default Responses. You may also want to take a look at the "CMSM 1.6" subflow. This is where the actual flows live that do the default actions for OCPP Requests.

[[images/CL_NR_Override_Examples.png]]

Some thing to keep in mind:

- The default "StatusNotificaton" invokes routines that call "SetChargingProfile" if the status is "pending" or "available". This limits the amperage that the EVSE can distrubute until the other Smart Charge Profile sets their limit. If you do not want this behavior you will need to override the "StatusNotification"
- StartTransaction, StopTransaction, and Authorize all call the defined SCM function (or override)

The following is the current javascript code that called to do balance load limiting smart charge management unless overridden:

```javascript
const currentTx = global.get("CSMS:SESSIONS") || []
const loadLimit = global.get("SITE:LoadLimit")
let adjustment = 1

let potential = 0

currentTx.forEach(function(sess) {
    potential += sess.amps
})

if (potential > loadLimit){
    // Calculate an adjustment %
    adjustment = 1 - ((( (potential - loadLimit ) / potential ) * 100) / 100)
}

currentTx.forEach(function(sess) {
    msg = {}
    msg.payload = {
        command: "SetChargingProfile",
        cbId: sess.cbId,
        data: {
            connectorId: sess.connectorId,
            csChargingProfiles: {
              chargingProfileId: 1,
              transactionId: sess.transactionId,
              stackLevel: 1,
              chargingProfilePurpose: "TxProfile",
              chargingProfileKind: "Absolute",
              chargingSchedule: {
                startSchedule: new Date().toISOString(),
                chargingRateUnit: "A",
                chargingSchedulePeriod: [
                    {
                        startPeriod: 0,
                        limit: sess.amps * adjustment,
                        numberPhases: 1
                    }
                ]
              }  
            }
        }
    }
    msg.potential = potential
    msg.adjustment = adjustment
    msg.loadLimit = loadLimit
    node.send(msg)
});

```

## Other Tools

### ModbusTCP

[[images/CL_NR_Modbus_flows.png]]
[[images/CL_NR_Modbustcp_Settings.png]]

### MQTT

[[images/CL_MQTT.png]]

### Grafana

[Grafana](https://grafana.com) is an open-source visualization and monitoring tool that helps you analyze and display data from various sources in real-time using interactive dashboards. It’s commonly used for observability, performance monitoring, and alerting in IT, DevOps, and IoT applications.

You can get to the Grafana interface by pointing your bowser to:

```html
http://<CIPio-Link Host IP>:3000
```

The first time you access Grafana, it will prompt you for a username and password. The default is "admin" / "admin". Grafana will immediately request that you change the password for the admin account.

Once in the user interface, go to the "Connections->Data Sources" page and select "Add data source"

[[images/CL_Grafana_Setup1.png]]

Select the "InfluxDB" data source to add it.

[[images/CL_Grafana_Setup2.png]]

Set the "HTTP->URL" to "<http://influx2:8086>"

Turn off the "Basic Auth" toggle

In the "Influx Details" section, change:

- Organization to "cipio"
- Token: (Copy and paste the INFLUX_TOKEN value from the CIP.io-Link root folder .env file )
  - Alternatively, you can create a new token in the InfluxDB UI itself to us instead
- Default Bucket to "OCPP" (or "Meters" or "ocpp_log")

This should now give you access to the time-series data saved by CIP.io-Link that you can use to make Grafana dashboards.

[[images/CL_Grafana_Setup3.png]]
