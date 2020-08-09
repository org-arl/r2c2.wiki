# Introduction
## Literature Review
### Distributed Software Architecture for Autonomous Vehicles (DSAAV)

The DSAAV architecture is extremely useful in creating modular AUVs and provides a uniform
software interface for all the command and control modules as well as the sensors and actuators.

DSAAV provides a control peer-to-peer communication architecture. It spreads the load and
traffic across all processes and databases. It has a central configuration database. It does not
require TCP/IP, thus it is light weight and can be implemented over Ethernet.
DSAAV has a four-layer architecture:
![dsaav](images/dsaav.png)

The RPC (Remote Procedure Call) Framework enables executing a procedure residing in a
different address space. For example, using the logging service RPC to log data from sensors. A
component can also broadcast a call to all modules if it does not specify a particular address.

The layer above RPC consists of three components { EComm (External Communication), Sensors
and Actuators, Core services (contains services for configuration of module, logging and health
monitoring). The top-most layer is the vehicle command and control layer that executes missions
with the help of the layers below it.

Every DSAAV software component runs in a container. The container act as a separate module
with multiple components inside it. A micro-controller runs a container as a single thread or 
process. The containers are deployed on various hardware nodes (Micro-controllers) in the
vehicle. The containers receive RPC requests for the components that reside in them. Thus,
DSAAV provides a modular approach to controlling the vehicle's behavior. Thus, it enables
users to add additional modules and MCUs and also update them using RPCs.

**The Starfish AUV:** 
Starfish is a project by the ARL that aims to develop a platform for cooperation between AUVs
and the AUV modules. The Starfish AUV is built using a modular design with 3 sections: nose,
tail and the command, control and communications section. The sections contain the various
sensors, actuators, communications modem and also slots for additional payloads. All these
modules are based on the DSAAV architecture. The core server contains configuration service,
logging service health monitor, UDP bridge and runs on a Linux node in the command, control
and communications section. The sensors and actuators are connected to microcontrollers in
that section which contains the required software drivers and they log their data in a central
logging server.

### Hierarchical Multi-Agent Command and Control System for Autonomous
Underwater Vehicles using Fjage and JC2

It provides a multi-agent approach where mission, navigation and vehicle control tasks are
allocated to individual software agents that are arranged in hierarchical order.\

**Architecture** All agents are self-contained and have a uniform software interface to enable
communication via messaging. The various agents and components used are (The are named
and function similar to positions on a submarine):

**Captain**- controls execution of missions and operator commands,
**Signaling officer**- Decodes messages and used for external communication,
**Safety Officer**- enforces Geofence and detects anomalies from a health monitor,
**Backseat Driver**- Generates mission points using sensor data and interacts with payload
modules,
**Executive Officer**- Communicates with navigator and Pilot to transfer points for waypoint
navigation,
**Navigator**- does Path planning using waypoints,
**Health Monitor**- The sensor and actuator drivers implement a monitor that analyzed the
incoming data from them,
**Pilot**- Converts waypoints to primitive vehicle control,
**Lookout**- Analyses data from sonar for obstacle detection,
**Mission Files**- contains mission points and mission tasks

![jc2Agents](images/jc2Agents.png)

**Fjage**: Fjage provides a platform for implementing the hierarchical agent-based system using
Java and Groovy. We can define the various components of an AUV using Fjage agents. We can
also define the behavior of an agent which it executes when active.

Agents use messages to interact with each other, thus we can also define various messages and
specify the recipient agent with the message behavior. Moreover, Fjage allows us to publish a
message to a topic without specifying the recipient agent. All agents that subscribe to that topic
receive the message. For example, we can subscribe to a topic called Vehicle Status which gives
the status of the AUV. (depth, bearing, etc)

Furthermore, Fjage also allows the user to define services which is a set of messages and behaviors
that an agent can provide. Thus, if we have a pool of agents that provide the same service, we
can request for an agent that provides the service and an available agent from the agent pool
will be returned. This makes it easier to access certain messages.