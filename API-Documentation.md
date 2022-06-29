# API Documentation

Endpoints:

- <a href="#comm">comm</a>
- <a href="#propagator">propagator</a>

<a name="comm" />

## comm

### Description

Used to send a protocol to an agent through agent_comm

### HTTP Request

`POST http://cosmos-web-backend/comm`

### Parameters

None

### Request Body

JSON-encoded protocol packet


<a name="propagator" />

## propagator

### Description

Propagate results for a specified set of initial conditions

### HTTP Request

`POST http://cosmos-web-backend/sim/propagator`

### Parameters

None

### Request Body

JSON-encoded set of initial conditions

These must be populated

| Key | Value |
| --- | --- |
| start | **Number**<br/>Start time of simulation (in MJD). |
| end   | **Number**<br/>End time of simulation (in MJD). |
| telem | **String**<br/>A comma-separated list of telem values to include for each node in the returned JSON. Available options to be documented. |
| arg   | **String**<br/>A JSON-encoded string of propagator arguments, see below table. |


| Key | Value |
| --- | --- |
| **Required** | |
| node_name | **String**<br/>Name of the node. Must be unique.
| px | **Number**<br/>X Position in ECI |
| py | **Number**<br/>Y Position in ECI |
| pz | **Number**<br/>Z Position in ECI |
| vx | **Number**<br/>X Velocity in ECI |
| vy | **Number**<br/>Y Velocity in ECI |
| vz | **Number**<br/>Z Velocity in ECI |
| **Optional** | |
| utc | **Number**<br/>Timestamp of the data for this node.<br/>If this is not equal to the start time of the simulation, the simulator will back or forward-propagate this node to match the start time.<br/><br/>If not provided, then it will be defaulted to the simulation start time. |
