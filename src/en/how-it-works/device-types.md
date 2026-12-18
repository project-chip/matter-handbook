---
label: Supported Device Types
order: 180
---

In order to be certified a Matter device must conform to one of the approved device types.

As of Matter 1.7 the following types are certifiable.

- [Utility Device Types](#utility-device-types)
  - [Root Node](#root-node)
  - [Power Source](#power-source)
  - [OTA Requestor](#ota-requestor)
  - [OTA Provider](#ota-provider)
  - [Bridged Node](#bridged-node)
  - [Electrical Sensor](#electrical-sensor)
  - [Device Energy Management](#device-energy-management)
  - [Secondary Network Interface](#secondary-network-interface)
  - [Joint Fabric Administrator](#joint-fabric-administrator)
- [Application Device Types](#application-device-types)
  - [Lighting](#lighting)
    - [On/Off Light](#onoff-light)
    - [Dimmable Light](#dimmable-light)
    - [Color Temperature Light](#color-temperature-light)
    - [Extended Color Light](#extended-color-light)
  - [Smart Plugs/Outlets and Other Actuators](#smart-plugsoutlets-and-other-actuators)
    - [On/Off Plug-in Unit](#onoff-plug-in-unit)
    - [Dimmable Plug-in Unit](#dimmable-plug-in-unit)
    - [Mounted On/Off Control](#mounted-onoff-control)
    - [Mounted Dimmable Load Control](#mounted-dimmable-load-control)
    - [Pump](#pump)
    - [Water Valve](#water-valve)
    - [Irrigation System](#irrigation-system)
  - [Switches and Controls](#switches-and-controls)
    - [On/Off Light Switch](#onoff-light-switch)
    - [Dimmer Switch](#dimmer-switch)
    - [Color Dimmer Switch](#color-dimmer-switch)
    - [Control Bridge](#control-bridge)
    - [Pump Controller](#pump-controller)
    - [Generic Switch](#generic-switch)
  - [Sensors](#sensors)
    - [Contact Sensor](#contact-sensor)
    - [Light Sensor](#light-sensor)
    - [Occupancy Sensor](#occupancy-sensor)
    - [Temperature Sensor](#temperature-sensor)
    - [Pressure Sensor](#pressure-sensor)
    - [Flow Sensor](#flow-sensor)
    - [Humidity Sensor](#humidity-sensor)
    - [On/Off Sensor](#onoff-sensor)
    - [Smoke CO Alarm](#smoke-co-alarm)
    - [Air Quality Sensor](#air-quality-sensor)
    - [Water Freeze Detector](#water-freeze-detector)
    - [Water Leak Detector](#water-leak-detector)
    - [Rain Sensor](#rain-sensor)
    - [Soil Sensor](#soil-sensor)
    - [Ambient Context Sensor](#ambient-context-sensor)
    - [Proximity Ranger](#proximity-ranger)
  - [Entry Control](#entry-control)
    - [Door Lock](#door-lock)
    - [Door Lock Controller](#door-lock-controller)
    - [Window Covering](#window-covering)
    - [Window Covering Controller](#window-covering-controller)
    - [Closure](#closure)
    - [Closure Panel](#closure-panel)
    - [Closure Controller](#closure-controller)
  - [HVAC](#hvac)
    - [Thermostat](#thermostat)
    - [Fan](#fan)
    - [Air Purifier](#air-purifier)
    - [Humidity Conditioner](#humidity-conditioner)
    - [Thermostat Controller](#thermostat-controller)
  - [Media](#media)
    - [Basic Video Player](#basic-video-player)
    - [Casting Video Player](#casting-video-player)
    - [Streaming Audio Player](#streaming-audio-player)
    - [Casting Audio Player](#casting-audio-player)
    - [Speaker](#speaker)
    - [Content App](#content-app)
    - [Casting Video Client](#casting-video-client)
    - [Video Remote Control](#video-remote-control)
  - [Generic](#generic)
    - [Mode Select](#mode-select)
    - [Aggregator](#aggregator)
  - [Robotic Devices](#robotic-devices)
    - [Robotic Vacuum Cleaner](#robotic-vacuum-cleaner)
  - [Appliances](#appliances)
    - [Refrigerator](#refrigerator)
    - [Temperature Controlled Cabinet](#temperature-controlled-cabinet)
    - [Room Air Conditioner](#room-air-conditioner)
    - [Laundry Washer](#laundry-washer)
    - [Dishwasher](#dishwasher)
    - [Cook Surface](#cook-surface)
    - [Cooktop](#cooktop)
    - [Microwave Oven](#microwave-oven)
    - [Extractor Hood](#extractor-hood)
    - [Oven](#oven)
    - [Laundry Dryer](#laundry-dryer)
  - [Energy Devices](#energy-devices)
    - [EVSE](#evse)
    - [Water Heater](#water-heater)
    - [Solar Power](#solar-power)
    - [Battery Storage](#battery-storage)
    - [Heat Pump](#heat-pump)
    - [Meter Reference Point](#meter-reference-point)
    - [Electrical Energy Tariff](#electrical-energy-tariff)
    - [Electrical Meter](#electrical-meter)
    - [Electrical Utility Meter](#electrical-utility-meter)
    - [Arc Fault Circuit Interrupter](#arc-fault-circuit-interrupter)
    - [Electrical Circuit Breaker](#electrical-circuit-breaker)
    - [Electrical Distribution Enclosure](#electrical-distribution-enclosure)
    - [Electrical Surge Protector](#electrical-surge-protector)
    - [Residual Current Circuit Breaker](#residual-current-circuit-breaker)
    - [Auxiliary Load Switch](#auxiliary-load-switch)
  - [Network Infrastructure Devices](#network-infrastructure-devices)
    - [Network Infrastructure Manager](#network-infrastructure-manager)
    - [Thread Border Router](#thread-border-router)
    - [Commissioning By Proxy](#commissioning-by-proxy)
  - [Cameras](#cameras)
    - [Camera](#camera)
    - [Floodlight Camera](#floodlight-camera)
    - [Video Doorbell](#video-doorbell)
    - [Intercom](#intercom)
    - [Audio Doorbell](#audio-doorbell)
    - [Snapshot Camera](#snapshot-camera)
    - [Chime](#chime)
    - [Camera Controller](#camera-controller)
    - [Doorbell](#doorbell)

## Utility Device Types

Utility device types may be include in any device.

### Root Node

All devices must include a Root Node on Endpoint 0. This endpoint is akin to a "read me first" endpoint that describes itself and the other endpoints that make up the node.

### Power Source

This utility device type can be used on one or more endpoints to describe the configuration and capabilities of a physical power source that provides power to one or more endpoints on a node.

### OTA Requestor

An OTA Requestor is a device that is capable of receiving an OTA software update.

### OTA Provider

An OTA Provider is a node that is capable of providing an OTA software update to other nodes on the same fabric.

### Bridged Node

A Bridged Node root endpoint is akin to a "read me first" endpoint that describes itself and any other endpoints that make up the Bridged Node. A Bridged Node endpoint represents a device on a foreign network, but is not the root endpoint of the bridge itself.

### Electrical Sensor

An Electrical Sensor device measures the electrical power and/or energy passing through it. This device type can be added to any matter device so that its electrical power and energy consumption or production can be reported.

### Device Energy Management

A Device Energy Management device provides reporting and optionally adjustment of the electrical power planned on being consumed or produced by the device.

This allows it to be used to help energy management systems to optimize the energy use across multiple devices in the home (e.g. to match the local solar power being generated, or to provide assistance to the grid).

### Secondary Network Interface

A Secondary Network Interface device provides an additional network interface on a node, supplementing the primary interface hosted by the Root Node endpoint. A node supporting multiple network interfaces typically hosts the primary interface on the Root Node endpoint, with secondary interfaces on other endpoints. The priority of each interface is determined by the number of the endpoint hosting it, with interfaces on lower-numbered endpoints given higher priority.

### Joint Fabric Administrator

A Joint Fabric Administrator device provides capabilities to manage the Joint Fabric Datastore and to issue an ICAC (Intermediate Certificate Authority Certificate) signed by the Joint Fabric Anchor Root CA. A client can use the Joint Commissioning Method to be commissioned onto the Joint Fabric, after which it can access the capabilities of the Joint Fabric Administrator.

## Application Device Types

### Lighting

#### On/Off Light

The On/Off Light is a lighting device that is capable of being switched on or off by means of a bound controller device such as an On/Off Light Switch or a Dimmer Switch. In addition, an on/off light is also capable of being switched by means of a bound occupancy sensor.

#### Dimmable Light

A Dimmable Light is a lighting device that is capable of being switched on or off and the intensity of its light adjusted by means of a bound controller device such as a Dimmer Switch or a Color Dimmer Switch. In addition, a Dimmable Light device is also capable of being switched by means of a bound occupancy sensor or other device(s).

#### Color Temperature Light

A Color Temperature Light is a lighting device that is capable of being switched on or off, the intensity of its light adjusted, and its color temperature adjusted by means of a bound controller device such as a Color Dimmer Switch.

#### Extended Color Light

An Extended Color Light is a lighting device that is capable of being switched on or off, the intensity of its light adjusted, and its color adjusted by means of a bound controller device such as a Color Dimmer Switch or Control Bridge. The device supports adjustment of color by means of hue/saturation, enhanced hue, color looping, XY coordinates, and color temperature. In addition, the extended color light is also capable of being switched by means of a bound occupancy sensor.

### Smart Plugs/Outlets and Other Actuators

#### On/Off Plug-in Unit

An On/Off Plug-in Unit is a device that is capable of being switched on or off by means of a bound controller device such as an On/Off Light Switch or a Dimmer Switch. The On/Off Plug-in Unit is typically used to control a conventional non-communicating light by switching its mains connection. Other appliances can be controlled this way as well.

#### Dimmable Plug-in Unit

A Dimmable Plug-In Unit is a device that is capable of being switched on or off and have its level adjusted by means of a bound controller device such as a Dimmer Switch or a Color Dimmer Switch. The Dimmable Plug-in Unit is typically used to control a conventional non-communicating light through its mains connection using phase cutting.

#### Mounted On/Off Control

A Mounted On/Off Control is a fixed device that provides power to another device that is plugged
into it, and is capable of switching that provided power on or off.

#### Mounted Dimmable Load Control

A Mounted Dimmable Load Control is a fixed device that provides power to another device that is
plugged into it, and is capable of being switched on or off and have its level adjusted. The Mounted
Dimmable Load Control is typically used to control a conventional non-communicating light
through its mains connection using phase cutting.

#### Pump

A Pump device is a pump that may have variable speed. It may have optional built-in sensors and a regulation mechanism. It is typically used for pumping fluids like water.

#### Water Valve

A Water Valve can be used to control the flow of water, including automatic closing after a specified duration, with optional features to support opening levels. It may optionally include flow measurement sensors.

#### Irrigation System

An Irrigation System is used to control a group of irrigation zones to water landscape, and is also commonly referred to as a "Sprinkler Controller" since it is often used in residential and commercial settings to control and schedule in-ground sprinkler systems for lawns. A physical irrigation system typically has a set of electrical terminals to which in-ground water valves are connected so that the system can actuate them.

### Switches and Controls

#### On/Off Light Switch

An On/Off Light Switch is a controller device that, when bound to a lighting device such as an On/Off Light, is capable of being used to switch the device on or off.

#### Dimmer Switch

A Dimmer Switch is a controller device that, when bound to a lighting device such as a Dimmable Light, is capable of being used to switch the device on or off and adjust the intensity of the light being emitted.

#### Color Dimmer Switch

A Color Dimmer Switch is a controller device that, when bound to a lighting device such as an Extended Color Light, is capable of being used to adjust the color of the light being emitted.

#### Control Bridge

A Control Bridge is a controller device that, when bound to a lighting device such as an Extended Color Light, is capable of being used to switch the device on or off, adjust the intensity of the light being emitted and adjust the color of the light being emitted. In addition, a Control Bridge device is capable of being used for setting scenes.

#### Pump Controller

A Pump Controller device is capable of configuring and controlling a Pump device.

#### Generic Switch

A generic switch can be either momentary or latching in state, with multiple positions.

The Generic Switch device type and the On/Off Light Switch device type both convey information about interactions with a switch to another device.

- The On/Off Light Switch will send On/Off/Toggle commands from its On/Off (client) cluster to a device implementing the On/Off (server) cluster to control the on/off functionality of that device. An On/Off Light Switch device can also implement Groups and Scenes clusters and thus send group and scene commands. Basically, it is targeted at directly sending control commands to other devices. The binding table is used to tell the device where to send the commands.
- The Generic Switch device type will send updates of attributes (for Latching Switch only) and events to subscribed parties which implement the Switch client cluster, as indications of inter­ action with the switch - leaving the interpretation (e.g. which device should be actuated because of the interaction) to the subscribed party. So it can be compared to a sensor-type device.

This allows a more comprehensive controller to combine the information from the switch with other inputs or information sources (e.g. time of day, user presence) to determine which control commands (e.g. on/off, scene recall, attribute change) are sent to other devices in the network.

### Sensors

#### Contact Sensor

The Contact Sensor is a device that reports a boolean state, typically open/closed.

#### Light Sensor

A Light Sensor device is a measurement and sensing device that is capable of measuring and reporting the intensity of light (illuminance) to which the sensor is being subjected.

#### Occupancy Sensor

An Occupancy Sensor is a measurement and sensing device that is capable of measuring and reporting the occupancy state in a designated area.

#### Temperature Sensor

A Temperature Sensor device reports measurements of temperature.

#### Pressure Sensor

A Pressure Sensor device measures and reports the pressure of a fluid.

#### Flow Sensor

A Flow Sensor device measures and reports the flow rate of a fluid.

#### Humidity Sensor

A humidity sensor (in most cases a Relative humidity sensor) reports humidity measurements.

#### On/Off Sensor

An On/Off Sensor is a measurement and sensing device that, when bound to a lighting device such as a Dimmable Light, is capable of being used to switch the device on or off.

#### Smoke CO Alarm

A Smoke CO Alarm device is capable of sensing smoke, carbon monoxide or both. It is capable of issuing a visual and audible alert to indicate elevated concentration of smoke or carbon monoxide.
Smoke CO Alarms are capable of monitoring themselves and issuing visual and audible alerts for hardware faults, critical low battery conditions, and end of service. Optionally, some of the audible alerts can be temporarily silenced. Smoke CO Alarms are capable of performing a self-test which performs a diagnostic of the primary sensor and issuing a cycle of the audible and visual life safety alarm indications.
Some smoke alarms can also be capable of adjusting sensitivity. A Smoke CO Alarm can also have the ability to detect and report humidity levels, temperature levels, and contamination levels.

#### Air Quality Sensor

An air quality sensor is a device designed to monitor and measure various parameters related to
the quality of ambient air in indoor or outdoor environments.

#### Water Freeze Detector

A Water Freeze Detector device is able to indicate the likelihood that water could potentially freeze in the current ambient conditions.

#### Water Leak Detector

A Water Leak Detector device is able to indicate if a water leak is detected.

#### Rain Sensor

A Rain Sensor device is able to indicate if rain is detected.

#### Soil Sensor

A Soil Sensor device reports measurements of soil values, such as moisture and, optionally, temperature.

#### Ambient Context Sensor

An Ambient Context Sensor is a sensing device that is capable of reporting ambient context sensing information such as human activity types, crowd detection, object identification, audio context, and activity prediction for the service area of interest.

#### Proximity Ranger

A Proximity Ranger is a device that conducts proximity ranging operations and reports ranging measurement data.

### Entry Control

#### Door Lock

A Door Lock is a device used to secure a door. It is possible to actuate a door lock either by means of a manual or a remote method.

#### Door Lock Controller

A Door Lock Controller is a device capable of controlling a door lock.

#### Window Covering

A window covering is a device that actuates a cover for a window, typically a blind. The covering can be vertical or horizontal and optionally the tilt of the sections in the covering can be changed.

#### Window Covering Controller

A Window Covering Controller is a device that controls a window covering device.

#### Closure

A Closure is an element that seals an opening, such as a window, door, cabinet, wall, facade, ceiling, or roof. It can contain one or more Closure Panel device types on separate child endpoints, with each Closure Panel representing a sub-component of the Closure that is capable of a change in state, typically through movement.

#### Closure Panel

A Closure Panel only exists as a part of a Closure device type, and represents a single panel aspect (such as the position of a blind or the tilt of slats) within that Closure. A panel can be used to express translation (the panel moving along one axis), rotation (the panel rotating around an axis of rotation), or modulation (the panel modifying its aspect to modulate a flow).

#### Closure Controller

A Closure Controller is a device capable of controlling a Closure.

### HVAC

#### Thermostat

A Thermostat device is capable of having either built-in or separate sensors for temperature, humidity or occupancy. It allows the desired temperature to be set either remotely or locally. The thermostat is capable of sending heating and/or cooling requirement notifications to a heating/cooling unit (for example, an indoor air handler) or is capable of including a mechanism to control a heating or cooling unit directly.

#### Fan

A Fan device is typically standalone or mounted on a ceiling or wall and is used
to circulate air in a room.

#### Air Purifier

An Air Purifier is a standalone device that is designed to clean the air in a room.
It is a device that has a fan to control the air speed while it is operating. Optionally, it can report on the condition of its filters.

#### Humidity Conditioner

A Humidity Conditioner is a device with the primary purpose of increasing or decreasing the humidity of an environment, or maintaining the humidity of an environment at a specified level.

#### Thermostat Controller

A Thermostat Controller is a device capable of controlling a Thermostat.

### Media

#### Basic Video Player

A Basic Video Player  represents a device that is able to play media to a physical output or to a display screen which is part of the device.
A Basic Video Player has playback controls (play, pause, etc.) and keypad remote controls (up, down, number input), but is not able to launch content and is not a content app platform.
For example, a Basic Video Player can be a traditional TV device a physical media playback device such as a DVD Player, or a device that provides input to another device like a TV or computer monitor.

#### Casting Video Player

A Casting Video Player  represents a device that is able to play media to a physical  output or to a display screen which is part of the device.
A Casting Video Player has basic controls for playback (play, pause, etc.) and keypad input (up, down, number input), and is able to launch content.
For example, a Casting Video Player can be a smart TV device, a TV Set Top Box, or a content streaming device that provides input to another device like a TV or computer monitor.

#### Streaming Audio Player

A Streaming Audio Player represents a device that is able to play audio to a physical output or to a speaker which is part of the device. It supports, at a minimum, media playback controls and content management features, including the ability to launch content.
For example, a Streaming Audio Player can be a smart speaker, an AV receiver, a soundbar, or a streaming audio device that provides output to another device like an amplifier.

#### Casting Audio Player

A Casting Audio Player supports the same features as a Streaming Audio Player, and additionally acts as a Commissioner, capable of commissioning Content Apps and remote-control clients.

#### Speaker

This feature controls the speaker volume of the device.
Unmute/mute is typically controlled using the On/Off cluster. A value of TRUE for the OnOff attribute represents the volume on (not muted) state, while a value of FALSE represents the volume off (muted) state. Volume level is typically controlled using the Level cluster.
A dedicated endpoint is needed because the On/Off cluster can also be used for other purposes, such as for power control.

#### Content App

A Content App is usually an application built by a Content Provider. A Casting Video Player with a Content App Platform is able to launch Content Apps and represent these apps as separate end­ points.

#### Casting Video Client

A Casting Video Client is a client that can launch content on a Casting Video Player, for example, a Smart Speaker or a Content Provider phone app.

#### Video Remote Control

A Video Remote Control is a client that can control a Video Player, for example, a traditional universal remote control.

### Generic

#### Mode Select

The Mode Select device type is a generic device type intended to be composed into other device types that offer a selection of modes to choose from, for example a selection of operating or cleaning modes.

#### Aggregator

The Aggregator device type aggregates a collection of endpoints as a group, for example the collection of Bridged Node endpoints present on a bridge. It represents the collection itself rather than any specific functionality of its members.

### Robotic Devices

#### Robotic Vacuum Cleaner

A robotic vacuum cleaner is a device capable of autonomous cleaning, the cleaning mode may be selected from a number of predefined options and the device should report back any error states.

### Appliances

#### Refrigerator

A refrigerator represents a device that contains one or more cabinets that are capable of chilling or freezing food. Examples of consumer products that can make use of this device type include refrigerators, freezers, and wine coolers.

#### Temperature Controlled Cabinet

A Temperature Controlled Cabinet only exists composed as part of another device type. It represents a single cabinet chilling or freezing food in a refrigerator, freezer, wine chiller or other similar device.

#### Room Air Conditioner

A Room Air Conditioner is a device with the primary function of controlling the air temperature in a single room.

#### Laundry Washer

A Laundry Washer represents a device that is capable of laundering consumer items. Any laundry washer product may utilize this device type.

#### Dishwasher

A dishwasher is a device that is generally installed in residential homes and is capable of washing dishes, cutlery, and other items associate with food preparation and consumption. The device can be permanently installed or portable and can have variety of filling and draining methods.

#### Cook Surface

A Cook Surface device type represents a heating object on a cooktop or other similar device. It is typically only used when composed as part of another device type.

#### Cooktop

A cooktop is a cooking surface that heats food either by transferring currents from an electromagnetic field located below the glass surface directly to the magnetic induction cookware placed above or through traditional gas or electric burners.

#### Microwave Oven

A Microwave Oven is a device with the primary function of heating foods and beverages using a magnetron. A Microwave Oven is a device which at a minimum is capable of being started and stopped and of setting a power level.

#### Extractor Hood

An Extractor Hood is a device that is generally installed above a cooking surface in residential kitchens. An Extractor Hood’s primary purpose is to reduce odors that arise during the cooking process by either extracting the air above the cooking surface or by recirculating and filtering it. It may also contain a light for illuminating the cooking surface.

#### Oven

An oven represents a device that contains one or more cabinets, and optionally a single cooktop, that are all capable of heating food. Examples of consumer products implementing this device type include ovens, wall ovens, convection ovens, etc.

#### Laundry Dryer

A Laundry Dryer represents a device that is capable of drying laundry items.

### Energy Devices

#### EVSE

An EVSE (Electric Vehicle Supply Equipment) is a device that allows an EV
(Electric Vehicle) to be connected to the mains electricity supply to allow it
to be charged (or discharged in case of Vehicle to Grid / Vehicle to Home
applications).

#### Water Heater

A water heater is a device that is generally installed in properties to heat
water for showers, baths etc.

#### Solar Power

A Solar Power device is a device that allows a solar panel array, which can
optionally be comprised of a set parallel strings of solar panels, and its
associated controller and, if appropriate, inverter, to be monitored and
controlled by an Energy Management System.

#### Battery Storage

A Battery Storage device is a device that allows a DC battery, which can
optionally be comprised of a set parallel strings of battery packs and
associated controller, and an AC inverter, to be monitored and controlled by an
Energy Management System in order to manage the peaks and troughs of supply and
demand, and/or to optimize cost of the energy consumed in premises. It is not
intended to be used for a UPS directly supplying a set of appliances, nor for
portable battery storage devices.

#### Heat Pump

A Heat Pump device is a device that uses electrical energy to heat either spaces
or water tanks using ground, water or air as the heat source. These typically
can heat the air or can pump water via central heating radiators or underfloor
heating systems. It is typical to also heat hot water and store the heat in a
hot water tank.

Note that the Water Heater device type can also be heated by a heat pump and has
similar requirements, but that device cannot be used for heating of spaces.

#### Meter Reference Point

A Meter Reference Point device provides details about tariffs and metering.

#### Electrical Energy Tariff

An Electrical Energy Tariff device defines a tariff for the consumption or production of electrical energy.

#### Electrical Meter

An Electrical Meter device meters the electrical energy being imported and/or exported for billing purposes.

#### Electrical Utility Meter

An Electrical Utility Meter device provides utility account information, as well as optional details about tariffs and metering.

#### Arc Fault Circuit Interrupter

An Arc Fault Circuit Interrupter is a device that cuts off an electrical power supply when it detects an arc fault.

#### Electrical Circuit Breaker

An Electrical Circuit Breaker device provides electrical protection for a circuit.

#### Electrical Distribution Enclosure

An Electrical Distribution Enclosure device represents an electrical breaker panel.

#### Electrical Surge Protector

An Electrical Surge Protector device provides voltage surge protection.

#### Residual Current Circuit Breaker

A Residual Current Circuit Breaker is a device that cuts off an electrical power supply when it detects an imbalance in current flow.

#### Auxiliary Load Switch

An Auxiliary Load Switch functions as a logical switch controlled by a utility (network operator or energy provider) that opens or closes a virtual circuit, enabling client devices to detect a change in state. The Auxiliary Load Switch is typically included as a part of a composed device type such as a smart energy meter.

### Network Infrastructure Devices

#### Network Infrastructure Manager

A Network Infrastructure Manager provides interfaces that allow for the management of the Wi-Fi,
Thread, and Ethernet networks underlying a Matter deployment, realizing the Star Network
Topology.

#### Thread Border Router

A Thread Border Router device type provides interfaces for querying and configuring the
associated Thread network.
Instances of physical devices categorized as Thread Border Routers encompass standalone Thread
Border Routers, conventional application devices like smart speakers, media streamers, and
lighting fixtures equipped with a Thread Border Router, as well as Wi-Fi Routers incorporating
Thread Border Router functionality.

#### Commissioning By Proxy

A Commissioning By Proxy device provides a proxy allowing a Commissioner to access network technologies not supported locally, or to extend the commissioning range of the Commissioner. The proxy encapsulates the Commissioner messages and converts them into the protocol specific messages according to the selected technology. This allows the Commissioner to provision devices onto the fabric without supporting the network technology, and to add new access network technologies to Matter without upgrading commissioners' hardware.

The commissioning process is owned by the Commissioner and Commissionee, with the proxy forwarding packets both ways without processing the contents. Examples of physical devices that could implement the Commissioning By Proxy device type are Wi-Fi gateway routers, or Wi-Fi (using PAF) or BLE dongles.

### Cameras

#### Camera

A Camera device is a camera that provides interfaces for controlling and transporting captured media, such as audio, video, or snapshots.

#### Floodlight Camera

A Floodlight Camera device is a composite device which combines a camera and a light, primarily used in security use cases.

#### Video Doorbell

A Video Doorbell device is a composite device which combines a camera and a switch to provide a doorbell with video and audio streaming.

#### Intercom

An Intercom is a device which provides two-way on demand communication facilities between devices. Examples include room-to-room systems in a house, or an entry door to individual units in a multi-tenant building.

#### Audio Doorbell

An Audio Doorbell device is composed in all cases with a generic switch to provide a doorbell with audio-only streaming.

#### Snapshot Camera

A Snapshot Camera device is a camera which can only support retrieving still images on-demand via the Capture Snapshot command in the Camera AV Stream Management cluster.

#### Chime

A Chime device is a device which can play from a range of pre-installed sounds, and is typically used with a Doorbell, Audio Doorbell, or Video Doorbell.

#### Camera Controller

A Camera Controller device is a device that provides interfaces for controlling and managing camera devices.

#### Doorbell

A Doorbell device is a switch which, when pressed, usually causes a Chime to activate.
