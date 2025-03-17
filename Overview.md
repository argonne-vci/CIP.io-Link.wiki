Welcome to the CIP.io-Link wiki!
# CIP.io-Link

CIP.io-Link is a next-generation, user-friendly evolution of [CIP.io](https://github.com/Argonne-National-Laboratory/CIP.io), designed for **local site deployment** of energy management and EV charging solutions. Developed as part of the **EVs@Scale** initiative, funded by the **U.S. Department of Energy**, CIP.io-Link leverages **Commercial Off-The-Shelf (COTS) hardware** to provide a flexible and scalable platform for managing EV charging infrastructure.

CIPio stands for Common Integration Platform. It is a set of open source applications working together in order to provide a basic way of communicating with each other and external hardware such as meters and services.

Its main focus is to act as a easily deployable Charge Station Management System (CSMS) that exists locally on sites where EV charging is taking place. It is designed to be a research platform for site and campus-level energy controls.

## :link: Quick Links

- [:link: Requirements](https://github.com/Argonne-National-Laboratory/CIP.io-Link?tab=readme-ov-file#requirements)
- [:link: Installation](https://github.com/Argonne-National-Laboratory/CIP.io-Link?tab=readme-ov-file#scroll-the-install-script)
- [:link: Documentation/Wiki](https://github.com/Argonne-National-Laboratory/CIP.io-Link/wiki)

## :key: Key Features

### Open Source Software  

CIP.io-Link is an **open-source** project, enabling broad community collaboration and extensibility.

### A Research-Driven, Deployment-Ready Platform

- Designed as a plug-and-play platform for easy smart charge management.
- Functions as a research platform for site and campus-level energy controls.
- Tailored to support experimental setups and foster innovation in VGI and energy management.

### Vision

CIPio Link bridges the gap between research and real-world application, enabling smoother adoption of modern energy management technologies at scale.

### CSMS (Charge Station Management System)  

- Provides a **local** CSMS user interface  
- Includes instructions for integrating **OCPP-compliant** charging stations (OCPP 1.6j)
  - Manage multiple EV charging stations
  - Manage EV drivers and their charging sessions
  - Track charging transactions and energy consumption
  - Employ charge manaaement strategies to optimize energy use and prevent overloads

### Core CIP.io Features  

- **Time-series database** for data storage and analysis  
- **MQTT broker** for efficient site-level messaging  
- **Customizable smart charge management**  

CIP.io-Link brings cutting-edge energy management tools into an **integrated, on-site** platform, enabling **efficient, reliable, and scalable** EV charging solutions.  

## :construction_worker: What gets installed?

By default, the CIP.io-Link installer installs the following:

- Docker (if not already isntalled)
- The following containerized apps
  - Node-Red
    - [OCPP nodes](https://www.npmjs.com/package/node-red-contrib-ocpp)
    - [OpenADR nodes](https://www.npmjs.com/package/@anl-ioc/node-red-contrib-oadr-ven)
    - [ModBUS nodes](https://www.npmjs.com/package/node-red-contrib-modbustcp)
    - [Dashboard nodes](https://www.npmjs.com/package/node-red-dashboard)
    - [Dashboard2 nodes](https://www.npmjs.com/package/@flowfuse/node-red-dashboard)
    - [InfluxDb nodes](https://www.npmjs.com/package/node-red-contrib-influxdb)
    - [Redis nodes](https://www.npmjs.com/package/node-red-contrib-redis)
    - [Flow-Manager](https://www.npmjs.com/package/node-red-contrib-flow-manager)
  - InfluxDb (v2)
  - ValKey (Redis fork)
  - Grafana
  - Mosquitto MQTT broker
  - Portainer container manager
  - git, crul, and jq (if not already installed)

### Application and Docker Hub references

Web Reference | Docker Hub Reference
------------ | --------------------
[Grafana](https://grafana.com) | [Grafana](https://hub.docker.com/r/grafana/grafana)
[Node-Red](https://nodered.org) | [Node-Red](https://hub.docker.com/r/nodered/node-red)
[InfluxDb](https://www.influxdata.com) | [InfluxDb](https://hub.docker.com/_/influxdb)
[ValKey](https://www.valkey.io) | [ValKey](https://hub.docker.com/r/valkey/valkey)
[Mosquitto](https://mosquitto.org/) | [Mosquitto](https://hub.docker.com/_/eclipse-mosquitto)
[Portainer](https://www.portainer.io) | [Portainer](https://hub.docker.com/r/portainer/portainer-ce)

