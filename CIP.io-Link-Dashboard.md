# Navigating the CIP.io-Link Dashboard

Once CIP.io-Link is installed and running, you can access the dashboard by navigating to the IP address of the server on port 1880. For example, if the server is running on 192.168.1.119, enter the following into your brower address bar:

```
http://192.168.1.119:1880/dashboard
```

This will direct your browser to the home tab of the CIP.io-Link dashboard. From here, you can navigate to the various tabs of the dashboard by clicking on the tabs at the left of the page. The tabs are as follows:

## Home

This is the dashboard home page. The layout is similar to other dashboards that you may already be familiar with. The home page provides a quick summary of of active, todays, and last 7 days of transaction, including energy. There is a graph of recent and current transactions Amperage loads. It also provides a map of the EVSEs if they are setup with coordinates in the EVSE settings.

There is a "hamburger" menu in the upper left corner of the page that can be used to collapse or expand the labels of the tabs along the left hand side of the dashbord.

At the top of the home page you'll see a banner. This banner can be disabled or customized with your own banner in the CIP.io-Link settings section.

[[images/CL_Home2.png]]

### The current load graph

This graph displays the current load for any current and recent past transactions. Each line on the graph represent an EVSE based on the connector/port that the transaction occurred on. The graph is updated every 5 seconds.

[[images/CL_HomeGraph1.png]]

### The EVSE Map

This map will display a marker to represent any EVSE that is configured with its coordinates. Doings so will allow you to see the location of the EVSE on the map. Clicking on the marker will display the EVSE information (name and location). The icon will be grey if the EVSE is precieved to be "offline", blue if it is communicating with CIP.io-Link, and show a vehickle icon if it is currently in use.

[[images/CL_Map.png]]

## EVSEs

This is the page where you will configure the EVSEs that will be allowed to connect to your CSMS. Unless you have an entry on this page for an EVSE, it will be denied a connection.

### EVSE List

The page main display is a list of all the EVSEs you have configured. If you have more EVSEs than the "Items per page" setting at the bottom of the list, you will need to navigate using the < and > buttons at the bottom of the list to see the rest of the EVSEs.

At the top of the list is a grey section labeled "Actions". On the left are two action buttons. The first is the refresh button used to refresh the list of EVSEs if you feel the data has become stale, and the second is a button to add a new EVSE to the list.

Next is the search box. Entering text here will filter the list shown based on if the text you enter is found in one of the searchable columns (name, type, amps)

Next is the list of EVSEs. The columns include:

| column | about |
| --------- | -------- |
| ChargeBoxId | This is the name given to the EVSE. It must be unique and is used to identify the EVSE in the system. |
| Type | This gives an indication of the type of EVSE. Defined types in CIP.io-Link are L1, L2, DCFC, XFC, and SIM |
| Amps | This is the Amps (per connector) the EVSE is capable of |
| Ports | The number of connectors / ports the EVSE has |
| p/w | Indicates if the EVSE has a set password needed to connect to the CSMS |
| lat | Latitude (optional: only needed for map display) |
| lon | Longitude (optional: only needed for map displayy) |
| Heart Icon | Will display a grey broken heart if EVSE is not connected, breen heart if it is communicating |
| Action Icons | See next table |

| Icon | Action |
| -------- | -------- |
| Square Grid | Only shown if EVSE is online. Opens OCPP Command dialog |
| Pencil Icon | This allows you to edit an the EVSE |
| Trash Icon | This will allow you to remove/delete the EVSE from the list |

[[images/CL_EVSEs.png]]

The "Types" column will try to interpret your entry and display it as a "pill" in that column.
The following are the types that CIP.io-Link interprets:

- L1 - Level 1
- L2 - Level 2
- DCFC - DC Fast Charger
- XFC - eXtreme Fast Charger
- SIM - Simulator

The list can be sorted by some columns. Simply click the column header to sort by that column. Clicking the column header again will reverse the sort order.

**NOTE:** **This is currently only used for display and sorting purposes and is not used to make any business logic in the CSMS.**

## Add/Update EVSE dialog

This dialog is displayed for updating existing or adding a new EVSE. The fields are as follows:

| Field | Explaination |
| -------- | -------- |
| ChargeBox ID | This is the name given to the EVSE. It must be unique and is used to identify the EVSE in the system. |
| Type | This gives an indication of the type of EVSE. Defined types in CIP.io-Link are L1, L2, DCFC, XFC, and SIM |
| Connectors | The number of ports/connectors on this EVSE. |
| Amperage | The number of Amps the EVSE is capable of. |
| Password | If the EVSE requires a password to connect, enter it here. |
| latitude | Lattitude coordinate of the EVSE if you wish to display it on the map |
| longitude | Longitude coordinate of the EVSE if you wish to display it on the map |
| Group | Currently unused. For future use |

[[images/CL_EditEVSE.png]]

### Send OCPP Message dialog

This dialog is accessible by clicking the square grid icon in the "Actions" column of the EVSE list. It is only available if the EVSE is online. It allows you to send an OCPP message to the EVSE. The fields are as follows:

- Unlock Connector
- Lock Connector
- Remote Start Transaction - You will need to enter the connector and TagId for the session
- Remote Stop Transaction - You will need to pick the transaction to stop.
- Trigger Message - This will send a trigger message to the EVSE.
  - BootNotification
  - StatusNotification
  - MeterValues
  - Heartbeat
  - DiagnosticsStatusNotification
  - FirmwareStatusNotification
- Clear Cache - This will clear the cache of the EVSE
- Soft Reset
- Hard Reset

[[images/CL_SendOCPPMsg.png]]

[[images/CL_TriggerMsg.png]]

## Drivers

This is the page where you configure the "driver" who are allowed to use the EVSEs. Actually, this is where you will be adding unique Tag IDs to the system. The Tag ID is the unique identifier that the EVSE will use to identify the driver. The Tag ID is typically an RFID card or key fob.

In the case where you want to allow anyone to use the EVSE without a Tag ID, you can add a "default" driver. This driver will be used when the EVSE is set up in "free-vend" mode and will send the same Tag ID defined on the EVSE for every transaction. Unlike the option in the CIP.io-Link settings for "Free-Vend" mode, this will allow you to have a different Tag ID for each EVSE, and therefore some EVSEs can require Tag IDs, while others allow free vending.

This page is similar to the EVSE page. At the top is a grey "Action" section with a refresh and "Add New" button. Next is a search box to filter the list of drivers. The list of drivers is displayed below the search box. Similarly there is a search box that allows you to filter the listed drivers/tags on name or Tag ID.

The Driver List has the following columns:

| column | about |
| --------- | -------- |
| Name | A name that helps identify the tagId. Can be a drivers name or whatever you want |
| Tag | This is the tagId. It must be unique and is used to identify the driver in the system. |
| Expires | If set, the date that the tagId will expire and be rejected if used |
| Enabled | Must be enabled to be used. Disabled tags will be rejected regardless of expiration date |
| Action Icons | See next table |

| Icon | Action |
| -------- | -------- |
| Pencil Icon | This allows you to edit a driver/tagId |
| Trash Icon | This will allow you to remove/delete a tag from the list |

[[images/CL_TagInfo.png]]

The list can be sorted by some columns. Simply click the column header to sort by that column. Clicking the column header again will reverse the sort order.

### Add/Update TagInfo dialog

This dialog is displayed for updating existing or adding a new Driver/TagId. The fields are as follows:

| Field | Explaination |
| -------- | -------- |
| Account Name | This is the name given to the TagId. |
| Tag ID | This is a unique Identifier for the entry. It can be number or alphanumeric string (no spaces) |
| Expiration | THis field lets you enter a date at which time the TagID will become invalid. Optional |
| Enabled | Click this checkbox to make the TagID usable. Uncheck it to disabled the use of the tag |

[[images/CL_EditTagInfo.png]]

## Transactions

This page shows a list of transactions that have occurred. The list is sorted by the most recent transaction first by default, but you can click on some of the column headers to sort by that column. The list is paged, so if you have more transactions than the "Items per page" setting at the bottom of the list, you will need to navigate using the < and > buttons at the bottom of the list to see the rest of the transactions.

The search box at the top of the list allows you to filter the list of transactions based on the text you enter. The list of transactions is displayed below the search box.

The Transactions List has the following columns:

| column | about |
| --------- | -------- |
| Time | The time that the transaction started or ended |
| command | "StartTransaction" or "StopTransaction" depending on if this is the start or end of a transaction |
| TxId | The unique Transaction ID associated with this session |
| EVSE | The EVSE that the transaction occurred on |
| Conn | The port or connector that the transaction occurred on |
| Meter | The meter value at the start or end of the transaction |
| View | Clicking on this "eye" icon takes you to the transaction details display |

[[images/CL_Transactions.png]]

### Transaction Detail

This page will display the meter values, transaction details, and charts for the selected transaction.

At the top of the page is a large blue button labeled "Return to Transaction List". This is a quick way to go back to the list of all transactions that brought you to this page.

Next is the actual Transaction ID of the session you are viewing. This is followed by the EVSE and Connector that the transaction occurred on. The start and end meter values of the transaction are displayed next. The total energy consumed during the transaction is displayed next, and finally the TagId for the session.

Next is the list of all the MeterValue messages that occurred while the transaction occurred. The list displays what may be a subset of values returned in the MeterValue message. Some items such as Temperature or multi-phase value readings are not displayed. The list has the following columsn:

| column | about |
| --------- | -------- |
| Time | The time that the meter value was taken |
| Current(A) | Current in amps |
| Volts(V) | Voltage in volts |
| Power(kW) | Power in kilowatts |
| Energy(kWh) | Energy in kilowatt hours |
| SOC(%) | State of Charge in percent (only available for DC Fast Charging) |

[[images/CL_TransactionDetail.png]]

## Transaction Graphs

Following the meter values is a set of graphs that display the meter values over time. The graphs are updated every 5 seconds.

[[images/CL_TransactionGraphs.png]]

## OCPP Logs

This page will display recent OCPP logs. This is a log of OCPP commands going back and forth between the CSMS and each EVSE. The list is sorted by the most recent log first by default, but you can click on some of the column headers to sort by that column. The list is paged, so if you have more logs than the "Items per page" setting at the bottom of the list, you will need to navigate using the < and > buttons at the bottom of the list to see the rest of the logs.

At the top of the page is a grey area labeled "Options". Here you can turn on or off response messages, Heartbeat message, and set how far back in time you wish for the log file to display items. By default, it shows the last 5 minutes, but can range as far back as 30 days.

The following is a list of the coumn headers and what they represent:

| column | about |
| --------- | -------- |
| Time | The time that the was received or sent|
| Origin | This will be either CS (EVSE) or CSMS, depending one which created the message |
| EVSE | The EVSE that the message is from or to |
| CMD | The OCPP 1.6 message request, or <response> if it is in response to a request |
| OCPP Message | The actual data part of the message |

[[images/CL_OCPPLog.png]]

The OCPP Log messages are useful for debugging and troubleshooting issues with the EVSEs. The log will update whenever a new OCPP message arrives, so there is no need to refresh the page. If you are on the last page, the list of log items should follow with updates.

## EVSE Configuration

This page allows you to see the OCPP configuration of the EVSE. There are a number of required (by OCPP) configuration parameters that each EVSE must have. In additional each EVSE OEM can add their own configuration parameters that are specific to the operation of their EVSE hardware. Each parameter can be either read-only or writable. The read-only parameters are displayed in a light grey color and are not editable.

The first input box on the page allows you to select which EVSE you want to query for its configuration parameters. Keep in mind that only EVSEs which are "online" with the CSMS at the time will be valid options to pick from since the CSMS needs to pull the congiguration values from the EVSE.

The next section is a grey "Actions" section. The only available action is to refresh the list. This will pull the configuration values from the EVSE and display them on the page.

Next is the "search" box, which allows you to search the "key" values.

The following is a list of the coumn headers and what they represent:

| column | about |
| --------- | -------- |
| Key | The configuration key value |
| Value | The value assigned to the key |
| Edit | The pencil icon allows you to edit the key value. Read-Only keys will be grey crossed out pencils |

**NOTE: All values are string values, regardless of if they are text, numbers, or boolean values**

[[images/CL_EVSEConfig.png]]

## Meters

The Meters page, by default, is not fed any data (the meters show nothing). The page can be disabled in the CSMSM settings page. If the page is disabled in the settings, the tab icon on the left will not be displaed as it is in the following screenshot.

If you wish to display meter information on this page, it is up to the end users to feed values to each component on the page from a custom page, most likely feeding it values read from MQTT or directly from the meters themselves (via Modbus?). More information on how to do this is in the custom configuration section of this wiki.

[[images/CL_Meters3.png]]

## Settings

This is the page where you can change some of the simple settings that the CSMS uses.

The folowing is a list of the settings and what they do:

| Setting | about |
| --------- | -------- |
| **Site** | |
| Show Home Page Banner | Show or hide the banner on the home page |
| Show Home Page Map | Show or hide the Map on the home page |
| Show Meters Page | SHow or hide the Meters Tab |
| Banner URL | The location of the banner graphic to display |
| Max Load Limit | Used by the defulat Smart Charge Management as a limit |
| **EVSE** | |
| Heartbeat Rate (seconds) | The value given to all EVSEs for their hearbeat rate |
| Meter Value Sample Rate (seconds) | How often you wish Meter Values to be sent |
| Free Vend Mode | Enables allowing all transactions on all EVSEs |

:note: The Banner URL can either be a graphic file found locally in CIP.io-Link or a URL to a graphics file. You can save your own banner graphics files in the local folder and load it. The banner will be displayed at the top of the home page.
WHen CIP.io-Link installs, it sets up a "public" folder in Node-Red that Node-Red can access. The folder is located:

```
CIP.io-Link/node-red/assets/
```

CIP.io-Link installs with 3 basic banners, but feel free to add your own.

[[images/CL_Settings.png]]

## Info

The info page displays some information about the current CIP.io-Link installation.

The about section has information about CIP.io-Link along with some useful links for both external websites and links to other application web interfaces that are part of CIP.io-Link such as the Docker management interface Portainer, and an advanced graphing tool, Grafana.

Next is the Version section that shows you the verison of CIP.io-Link you are running. This is useful for troubleshooting and support.

And last is the CSMS URL. This is a handy reference for the CSMS URL you will need to configure each EVSE with in order for it to connect to the CMSM. Please note that the IP address shown is a best guess from CIP.io-Link as to the open IP address your hardware has an intra/internet connection on. This may or may not be accurate and may represent one of may IP addresses assigned to your device.

[[images/CL_Info.png]]
