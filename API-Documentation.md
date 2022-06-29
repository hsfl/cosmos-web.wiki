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