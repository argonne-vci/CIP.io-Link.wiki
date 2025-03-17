# Advanced CIP.io-Link Customizations

You may wish to add your own functionality or alter some of CIP.io-Link's behavior. This document will guide you through some of the more advanced customizations that are possible.

This wiki documentation assumes you are familiar with such things as Node-Red flow editing. It is not the intenstion of this document to be a programming tutorial. Edit or adding fucntionality to CIP.io-Link will require some programming knowledge.

You can get to the Node-Red editor by pointing your browser at:

```
http://<host ip address>:1880
```

### Architecture

CIP.io-Link primarily consists of a container environment running Node-Red, a Node.js based flow editor, and a collection of Node-Red plugins. Other containers in the system are a timeseries database (InfluxDB2), an in memory database (Redis/Valkey), a graphical presentation app (Grafana), and a light weight MQTT broker (Mosquitto) used to publish and subscribe to messages. The Node-Red flows are the primary interface to the EVSEs and the other containers.

[[images/CL_CIPio_Arch.png]]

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

## Overriding OCPP Reqests from EVSEs

## Other Tools

### ModbusTCP

### Grafana

### MQTT

