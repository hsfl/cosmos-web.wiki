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
| telem | **String**<br/>A comma-separated list of telem values to include for each node in the returned JSON. See <a href="#telem">this</a> table for accepted values. |
| nodes   | **String**<br/>An array of nodes with initial conditions, see <a href="#telem">this</a> table. |

The nodes key above is an array of the below dicts.
<a name="node" />
| Key | Value |
| --- | --- |
| **Required** | |
| name | **String**<br/>Name of the node. Must be unique.
| _frame_ | **Dict**<br/>_frame_ is the frame of reference used to initialize the position of the node.<br/>Accepted values for _frame_ are: eci, phys, kep<br/>The elements inside _frame_ are defined in <a href="#frame">this</a> table. |
| **Optional** | |
| utc | **Number**<br/>Timestamp of the data for this node.<br/>If this is not equal to the start time of the simulation, the simulator will back or forward-propagate this node to match the start time.<br/><br/>Default: simulation start time. |
| shape | **String**<br/>The shape of the satellite. Mass is calculated from this shape. This will be expanded on in the future.<br/>Accepted values: U1, U2, U3, U6, U12<br/>Defaults: U3, a 3U cubesat. |
| force | **Dict**<br/>Acceleration applied in each of x,y,z axes of node in ECI frame. Use keys: ax, ay, az.<br/>Defaults: 0 for all axes. |

Format for _frame_, a dict containing key/values as documented in this table.
<a name="frame" />
| Key | Value |
| --- | --- |
| **eci** | Key/values below must be included if _frame_ is "eci". |
| px | **Number**<br/>X Position in meters. |
| py | **Number**<br/>Y Position in meters. |
| pz | **Number**<br/>Z Position in meters. |
| vx | **Number**<br/>X Velocity in meters. |
| vy | **Number**<br/>Y Velocity in meters. |
| vz | **Number**<br/>Z Velocity in meters. |
| **phys** | Key/values below must be included if _frame_ is "phys". |
| lat | **Number**<br/>Latitude in radians. |
| lon | **Number**<br/>Latitude in radians.|
| alt | **Number**<br/>Altitude in meters. |
| angle | **Number**<br/>Angle of the orbit in radians. |
| **kep** |  Key/values below must be included if _frame_ is "kep". |
| ea | **Number**<br/>Eccentric anomaly. |
| inc | **Number**<br/>Orbital inclination (i) in radians. |
| ap | **Number**<br/>Argument of perigee (ω). |
| raan | **Number**<br/>Right ascension of the ascending node (Ω) in radians. |
| ecc | **Number**<br/>Eccentricity (e). |
| sma | **Number**<br/>Semi-major axis (a) in meters.  |


These are the available telem keys to return.
<a name="telem" />
| Telem Key | Returns |
| --- | --- |
| poseci | Returns position of node in ECI in a dict "eci" containing keys: px, py, pz |
| veleci | Returns velocity of node in ECI in a dict "eci" containing keys: vx, vy, vz |
| acceci | Returns acceleration of node in ECI in a dict "eci" containing keys: ax, ay, az |
| atteci | Returns attitude of node in ECI in a dict "eci" containing keys: qx, qy, qz, qw |
| posphys | Returns position of node in PHYS in a dict "phys" containing keys: lat, lon, alt |
| poskep | Returns position of node in Keplerian elements in a dict "kep" containing keys: ea, inc, ap, raan, ecc, sma |

### Returns

A JSON array of dicts with node snapshots.