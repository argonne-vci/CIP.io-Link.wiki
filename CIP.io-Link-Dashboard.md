# Navigating the CIP.io-Link Dashboard

Once CIP.io-Link is installed and running, you can access the dashboard by navigating to the IP address of the server on port 1880. For example, if the server is running on 192.168.1.119, enter the following into your brower address bar:

```
http://192.168.1.119:1880/dashboard
```

This will direct your browser to the home tab of the CIP.io-Link dashboard. From here, you can navigate to the various tabs of the dashboard by clicking on the tabs at the left of the page. The tabs are as follows:

## Home

This is the dashboard home page. The layout is similar to other dashboards that you may already be familiar with. The home page provides a quick summary of of active, todays, and last 7 days of transaction, including energy. There is a graph of recent and current transactions Amperage loads. It also provides a map of the EVSEs if they are setup with coordinates in the EVSE settings.

There is a "hamburger" menu in the upper left corner of the page that can be used to collapse or expand the labels of the tabs along the left hand side of the dashbord.

[[images/CL_Home2.png]]

### The current load graph

This graph displays the current load for any current and recent past transactions. Each line on the graph represent an EVSE based on the connector/port that the transaction occurred on. The graph is updated every 5 seconds.

[[images/CL_Home_Graph1.png]]

### The EVSE Map

This map will display a marker to represent any EVSE that is configured with its coordinates. Doings so will allow you to see the location of the EVSE on the map. Clicking on the marker will display the EVSE information (name and location). The icon will be grey if the EVSE is precieved to be "offline", blue if it is communicating with CIP.io-Link, and show a vehickle icon if it is currently in use.

[[images/CL_Map.png]]

## EVSEs

[[images/CL_EVSEs.png]]
[[images/CL_EditEVSE.png]]
[[images/CL_SendOCPPMsg.png]]

## Drivers

[[images/CL_TagInfo.png]]
[[images/CL_EditTagInfo.png]]

## Transactions

[[images/CL_Transactions.png]]
[[images/CL_TransactionDetail.png]]

## OCPP Logs

[[images/CL_OCPPLog.png]]

## EVSE Configuration

[[images/CL_EVSEConfig.png]]

## Meters

[[images/CL_Meters.png]]

## Settings

[[images/CL_Settings.png]]

## Info

[[images/CL_Info.png]]
