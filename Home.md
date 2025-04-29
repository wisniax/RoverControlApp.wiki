# Welcome to the RoverControlApp Wiki!

<!-- Written by [Jakub Wiśniewski](https://www.linkedin.com/in/jakub-wi%C5%9Bniewski-0a1b21273/) -->

## Table of Contents

- [Introduction](#toc-introduction)
- [How To Contribute](#toc-contribute)
- [API](#toc-api)
  - [MQTT Rover Status](#toc-rover-status)
  - [MQTT Rover Control](#toc-rover-control)
  - [MQTT Manipulator Control](#toc-manipulator-control)
  - [MQTT Sampler Control](#toc-sampler-control)
  - [MQTT Battery Control](#toc-battery-control)
  - [MQTT Wheels Feedback](#toc-wheels-feedback)
  - [MQTT Battery Info](#toc-battery-info)
  - [MQTT Mission Status](#toc-mission-status)
  - [MQTT Set Point Of Interest](#toc-set-point)
  - [MQTT Feedback with a list of active objects](#toc-feedback-active-obj)

## <a id="toc-introduction"></a>Introduction

This document covers how to implement Rover Control via this App. Still WiP.

## <a id="toc-contribute"></a>How To Contribute

If you wonder how to setup environment for this project [you should see this](https://github.com/wisniax/RoverControlApp/wiki/Developer-Environment-Setup)

As for contribution part:

1. Create fork of this repository
2. Make changes
3. Create Pull Request

## <a id="toc-api"></a>API

### <a id="toc-rover-status"></a> MQTT Rover Status
This sends a JSON-serialized message across MQTT with status, defined as such:
```
public class RoverStatus
{
	public CommunicationState CommunicationState { get; set; } = CommunicationState.Closed;
	public bool PadConnected { get; set; }
	public ControlMode ControlMode { get; set; } = ControlMode.EStop;
	public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
```
With enums defined as such:
> ```
> public enum CommunicationState
> {
> 	Created = 0,
> 	Opening = 1,
> 	Opened = 2,
> 	Closing = 3,
> 	Closed = 4,
> 	Faulted = 5
> }
> public enum ControlMode
> {
> 	EStop = 0,
> 	Rover = 1,
> 	Manipulator = 2,
> 	Sampler = 3,
> 	Autonomy = 4
> }
>  ```

Topic definition (from settings): `(MqttTopic)/(MqttTopicRoverStatus)`.
> Default path: `RappTORS/RoverStatus`

The example message looks like this:
`{"CommunicationState":4,"PadConnected":false,"ControlMode":0,"Timestamp":1690702283284}`




### <a id="toc-rover-control"></a> MQTT Rover Control
This sends a JSON-serialized message across MQTT to control rover, defined as such:
```
public class RoverControl
{
	public double Vel { get; set; }
	public double XAxis { get; set; }
	public double YAxis { get; set; }
	public KinematicMode Mode { get; set; } = KinematicMode.Compatibility;
	public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
```
With enum defined as such:
> ```
> public enum KinematicMode
> {
> 	Compatibility = 0,
> 	Ackermann = 1,
> 	Crab = 2,
> 	Spinner = 3,
> 	EBrake = 4
> }
> ```

Topic definition (from settings): `(MqttTopic)/(MqttTopicRoverControl)`
> Default path: `RappTORS/RoverControl`

The example message looks like this:
`{"Vel":0.41695502400398254,"XAxis":-0.37325748801231384,"YAxis":0.28970861434936523,"Mode":2,"Timestamp":1745959834489}`

### <a id="toc-manipulator-control"></a> MQTT Manipulator Control

This sends a JSON-serialized message across MQTT to control rover, defined as such:
```
public class ManipulatorControl
{
	public float Axis1 { get; set; } = 0;
	public float Axis2 { get; set; } = 0;
	public float Axis3 { get; set; } = 0;
	public float Axis4 { get; set; } = 0;
	public float Axis5 { get; set; } = 0;
	public float Axis6 { get; set; } = 0;
	public float Gripper { get; set; } = 0;
	public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
```
With values range being `-1:1`
and `Timestamp` being Unix Time Milliseconds standard

Topic definition (from settings): `(MqttTopic)/(MqttTopicManipulatorControl)`
> Default path: `RappTORS/ManipulatorControl`

The example message looks like this:
`{"Axis1":0.1001,"Axis2":-0.6493,"Axis3":0.33142,"Axis4":-0.7604548,"Axis5":0.3476,"Axis6":0.1751,"Gripper":0,"Timestamp":1689672174749}`

### <a id="toc-sampler-control"></a> MQTT Sampler Control

This sends a JSON-serialized message across MQTT to control the sampler and skibidi toilets, defined as such:
```
public class SamplerControl
{
	public float DrillMovement { get; set; } = 0f;
	public float PlatformMovement { get; set; } = 0f;
	public float DrillAction { get; set; } = 0f;
	public float ContainerDegrees0 { get; set; } = 0f;
	public float ContainerDegrees1 { get; set; } = 0f;
	public float ContainerDegrees2 { get; set; } = 0f;
	
	public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
```
Values:
- `DrillMovement`, `PlatformMovement`, and `DrillAction` in range: `-1:1`
- `ContainerDegrees0`, `ContainerDegrees1`, and `ContainerDegrees2` in range: `0:180`
- `Timestamp` is in Unix Time Milliseconds format

Topic definition (from settings): `(MqttTopic)/(MqttTopicSamplerControl)`
> Default path: `RappTORS/SamplerControl`

The example message looks like this:
`{"DrillMovement":-0.26115146,"PlatformMovement":-0.26115146,"DrillAction":0,"ContainerDegrees0":180,"ContainerDegrees1":33.1,"ContainerDegrees2":154.3,"Timestamp":1745960337848}`

### <a id="toc-battery-control"></a> MQTT Battery Control
This sends a JSON-serialized message across MQTT to hotswaps, defined as such:
```
public class BatteryControl
{
	public int Slot { get; set; }
	public BatterySet Set { get; set; } = BatterySet.Auto;
	public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
```
With enum defined as such:
> ```
> public enum BatterySet
> {
> 	Auto = 0,
> 	On = 1,
> 	Off = 2
> }
> ```
Where `Slot` is a slot number a battery we want to control is connected to

Topic definition (from settings): `(MqttTopic)/(MqttTopicBatteryControl)`
> Default path: `RappTORS/BatteryControl`

### <a id="toc-wheels-feedback"></a> MQTT Wheels feedback
Here the App should receive JSON-serialized message via MQTT with the data of 1 wheel (out of 4) that looks like this:
```
{"VescId":123,"ERPM":456,"Current":6.28000020980835,"DutyCycle":1.100000023841858,"AhUsed":2.200000047683716,"AhCharged":3.299999952316284,"WhUsed":4.400000095367432,"WhCharged":5.5,"TempFet":6.599999904632568,"TempMotor":7.699999809265137,"CurrentIn":8.800000190734864,"PidPos":9.899999618530274,"Tachometer":10.0,"VoltsIn":11.100000381469727,"ADC1":12.199999809265137,"ADC2":13.300000190734864,"ADC3":14.399999618530274,"PPM":15.5,"Timestamp":1709149075503}
```
Values are in SI units, with the exception of `Timestamp` being Unix Time Milliseconds standard

Property `VescId` is different for each wheel (up to 4 for now) and the assignment of `VescId` -> Wheel (e.g. Wheel Top-Left) should be modifiable via settings.

Topic definition (from settings): `(MqttTopic)/(MqttTopicWheelsFeedback)`
> Default path: `RappTORS/WheelsFeedback`


### <a id="toc-battery-info"></a> MQTT Battery Info
Here the App should receive JSON-serialized message via MQTT to be deserialized by this class:
```
public class BatteryInfo
{
	public int Slot { get; set; }
	public int ID { get; set; }
	public float ChargePercent { get; set; }
	public float Voltage { get; set; }

	public BatteryStatus Status { get; set; }
	public HotswapStatus HotswapStatus { get; set; }
	public float Current { get; set; }
	public int Temperature { get; set; }
	public int Time { get; set; }
}
```
With enums defined as such:
```
public enum BatteryStatus
{
	Disconnected = 0,
	Charging = 1,
	Discharging = 2,
	Full = 3,
	Rest = 4,
	Fault = 5,
	Empty = 6
}

public enum HotswapStatus
{
	OffMan = 0,
	OnMan = 1,
	OffAuto = 2,
	OnAuto = 3
}
```

Where:
- `Slot` is a slot number a battery is connected to,
- `ID` is a unique battery ID


Example message:
```
{"Slot": 2,"ID": 145,"ChargePercent": 61.2,"Voltage": 21.2,"Status": 1,"HotswapStatus":1,"Current": 1.2,"Temperature": 30,"Time": 162}
```

Topic definition (from settings): `(MqttTopic)/(MqttTopicBatteryInfo)`
> Default path: `RappTORS/BatteryInfo`

### <a id="toc-mission-status"></a> MQTT Mission Status

This sends a JSON-serialized message across MQTT with actual Mission Status, defined as such:
```
public class RoverMissionStatus
{
	public MissionStatus MissionStatus { get; set; }
	public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
```
With `Timestamp` being Unix Time Milliseconds standard and
with enum defined as such:
> ```
> public enum MissionStatus
> {
> 	Created = 0,
> 	Starting = 1,
> 	Started = 2,
> 	Stopping = 3,
> 	Stopped = 4,
> 	Interrupted = 5
> }
>  ```

Topic definition (from settings): `(MqttTopic)/(MqttTopicMissionStatus)`
> Default path: `RappTORS/MissionStatus`

> Retain: ON

The example message looks like this:
`{"MissionStatus":5,"Timestamp":1689672174749}`


### <a id="toc-set-point"></a> MQTT Set Point

This sends a JSON-serialized message across MQTT to Set Point on map, defined as such:
```
public class RoverSetPoint
{
	public PointType PointType { get; set; }
	public string? Target { get; set; }
	public string? Description { get; set; }
	public PhotoType PhotoType { get; set; }
	public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
```
With `Timestamp` being Unix Time Milliseconds standard and
with enums defined as such:
> ```
> public enum PointType
> {
> 	Landmark = 0,
> 	Obstacle = 1,
> 	RemovePoint = 2,
> 	CreatePoly = 3,
> 	AddPointToPoly = 4,
> 	RemovePoly = 5,
> }
> public enum PhotoType
> {
> 	None = 0,
> 	Generic = 1,
> 	Spheric = 2
> }
>  ```

Topic definition (from settings): `(MqttTopic)/(MqttTopicSetPoint)`
> Default path: `RappTORS/KMLNode/SetPoint`

The example message looks like this:
`{"PointType":3,"PointName":"Reactor_Area","PhotoType":0,"Timestamp":1689672174749}`


### <a id="toc-feedback-active-obj"></a> MQTT Feedback with list of active objects

```
public class ActiveKmlObjects
{
	public List<string> area { get; set; }
	public List<string> poi { get; set; }
	public long Timestamp { get; set; }
}
```

> Default path: `RappTORS/KMLNode/ActiveKMLObjects`

### <a id="toc-generate-kml"></a> MQTT Force KML save
WIP