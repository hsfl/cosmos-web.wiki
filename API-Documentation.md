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

These must be provided.

| Key | Value |
| --- | --- |
| start | **Number**<br/>Start time of simulation (in MJD). |
| simdt | **Number**<br/>The simulation time step in seconds. A snapshot of the nodes' current telemetry will be output for every simdt timestep. |
| end   | **Number**<br/>End time of simulation (in MJD).<br/>Exactly one of either end or runcount must be provided. |
| runcount   | **Number**<br/>Number of time steps the propagator will be run for. The total runtime of the simulation will thus be simdt*runcount seconds.<br/>Exactly one of either end or runcount must be provided. |
| telem | **String**<br/>A comma-separated list of telem values to include for each node in the returned JSON. Available options to be documented. |
| nodes   | **String**<br/>An array of nodes with initial conditions, see below table. |

The nodes key above is an array of the below dicts.

| Key | Value |
| --- | --- |
| **Required** | |
| name | **String**<br/>Name of the node. Must be unique.
| frame | **String**<br/>Accepted values are: eci, phys, or kep.<br/>Specifies the frame of reference used to initialize the position of the node. The positional elements of the specified frame must then be provided, listed below. |
| **Positional elements** | |
| px | **Number**<br/>X Position in ECI.<br/>Must be provided if eci is specified as the frame. |
| py | **Number**<br/>Y Position in ECI.<br/>Must be provided if eci is specified as the frame. |
| pz | **Number**<br/>Z Position in ECI.<br/>Must be provided if eci is specified as the frame. |
| vx | **Number**<br/>X Velocity in ECI.<br/>Must be provided if eci is specified as the frame. |
| vy | **Number**<br/>Y Velocity in ECI.<br/>Must be provided if eci is specified as the frame. |
| vz | **Number**<br/>Z Velocity in ECI.<br/>Must be provided if eci is specified as the frame. |
| lat | **Number**<br/>Latitude in radians.<br/>Must be provided if phys is specified as the frame. |
| lon | **Number**<br/>Latitude in radians.<br/>Must be provided if phys is specified as the frame. |
| alt | **Number**<br/>Altitude in meters.<br/>Must be provided if phys is specified as the frame. |
| angle | **Number**<br/>Angle of the orbit in radians.<br/>Must be provided if phys is specified as the frame. |
| ea | **Number**<br/>Eccentric anomaly.<br/>Must be provided if kep is specified as the frame. |
| inc | **Number**<br/>Orbital inclination (i) in radians.<br/>Must be provided if kep is specified as the frame. |
| ap | **Number**<br/>Argument of perigee (ω).<br/>Must be provided if kep is specified as the frame. |
| raan | **Number**<br/>Right ascension of the ascending node (Ω) in radians.<br/>Must be provided if kep is specified as the frame. |
| ecc | **Number**<br/>Eccentricity (e).<br/>Must be provided if kep is specified as the frame. |
| sma | **Number**<br/>Semi-major axis (a) in meters.<br/>Must be provided if kep is specified as the frame. |
| **Optional** | |
| utc | **Number**<br/>Timestamp of the data for this node.<br/>If this is not equal to the start time of the simulation, the simulator will back or forward-propagate this node to match the start time.<br/><br/>If not provided, then it will be defaulted to the simulation start time. |
