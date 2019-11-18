## Mesh Networking - Notes 11/11

### Mesh Networks: 

Characteristics:

Not centralized (form of Ad Hoc Network)

Can be strongly connected, not required

Self-configuring/Self-Healing

Need Gateway to facilitate client to mesh communication

Applications:

IoT: Internet of Things - GoogleNest

Drone Swarms:

Creates wireless infrastructure (Google Loon)

Catastrophe recovery (connectedness)

Balloon Mesh for Navy

Failure Tolerance:

No Single Point of Failure

Redundant: i.e. Flooding (Broadcast)

Highly dependent on Routing

Gateways are important as points of failure

Efficiency:

Minimal infrastructure (low hardware components)

Nodes entering and leaving have a big effect on overhead

Larger bandwidth: if you load/split (too many hops can lead to higher transmission delay which leads to a decrease in throughput)

Designated routing algorithm has a huge effect on efficiency

Limit of Usability:

Capacity (bandwidth of each node)

Memory of each node for routing/forwarding

Protocol overhead (existing messages)

Requires a minimum # of nodes


### Ad-Hoc Networks:

Characteristics:

Does not rely on pre-existing infrastructure

Does not need a “base station” for communication

Favorited and used for LANS

All nodes function as a host and router

Applications:

A temporary solution for the long run LAN

Military communications

Failure Tolerance:

Slow reaction and susceptible for packet routing (Proactive Routing)

High latency using flooding technique  (Reactive Routing)

Reactions depend on high traffic volume (Hybrid Routing)

Use coordinates to determine route (Position Based Routing)

Efficiency:

Minimal infrastructure

Routing algorithm has a huge effect on efficiency

Nodes entering and leaving have a big effect on overhead

Limit of Usability:

Capacity (bandwidth of each node)

Memory of node

Routing protocol

## Dynamic Mesh and Metrics

Different forms of multiplexing (FDM vs TDM or something in between)

Different Numbers of Channels(Multi channel vs singular channel)

What works best for our choice of routing algorithm

What works best for our choice of mesh network design 