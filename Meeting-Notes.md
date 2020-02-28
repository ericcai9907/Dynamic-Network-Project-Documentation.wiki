## Meeting Notes - Meeting with Professor Levorato 11/14/19

Dynamic networks -> look into mobile adhoc networks/ dynamic ad hoc networks

Maybe look into hierarchical structure and build a backbone with mesh network

One channel use is probably more efficient than the use of many channels 
 Focus on TDM 

Problem is more like a sensor network; information sink and how to 

Dynamic routing, 

For tests use plots on average delays or effective ranges etc

Look into access points

Look at using things like images streams and the degradation and its relation to hops, nodes,

Transport layer Quic by google protocol 


## Meeting Notes- Meeting with Davide 11/8/19

Notes 11/8

Mesh Network (WiFi - Wireless)

Characteristics

Applications

Failure Tolerance

Efficiency

Limit Usability

“Hybrid solution in which everyone is physically connected done through some fashion”

Todo: Presentation on Wireless Mesh Networks and how B.A.T.M.A.N operates

Frequency Division Multiplexing, Wi-Fi 2.4 GHz

Time Division Multiplexing

Maximum Transmission Unit (MTU)

1 packet ~ 1500 B

10 Hz

Multi-cast

Uni-cast

Broadcast

Alternative Protocols

Physical Point of View

Static “wired” → shouldn’t be a problem

## Meeting Notes - Meeting with Davide 11/13/19
Sphinx - python documentation website

Github.io or Github

Keep Running documentation

Look into dynamic mesh and specific metrics 

Real-time distributed task management in dynamic networks involving drones.

Problem is drone networks; heavy tasks/ etc on drone heavy computation use or over use of power 

Moving these calculations to other nodes that can be used

How to decide which nodes/other device to offload

Reactive solution -> what works works, what doesnt find new 

Problems - patterns that repeat due to geospatial correlations

Servers / access points dont move much

Might want to remember edge servers for considerations

In certain situations: compute locally

HYDRA - middleware that is trying to embed the interaction with the drone itself with the software of the task offloading 
Opportunistic offloading

## Meeting Notes with Davide 11/22/19

Ideas for testing: 
use Iperf, move 5 steps, records GPS coords, record Iperf reading/throughput
-take static tests -> no interference
-take moving tests -> simulated aerial interference

-Run multiple tests (samples)
[19] on sliwa article (raw data) 

Iperf - decide how much data to send thru the network
Use batman - traceroute

Use line of sight tests 
try test where we have one node moving in a straight line in set distance
have another node at halfway point and see how network reacts

## Meeting Notes with Davide 11/22/19
- use a rope/ethernet cable to measure distance to yield fixed interval (when testing ranges) 
- Iperf us limited, write own application 
- transfer different type of data over pics to see/analyze ranges, speeds, etc METRICS
- use antennas -> support Ad-hoc mode
- Iperf flag, usually pushes as much as possible 
- improve results next time ; iperf -t 120; -i 1
- ~ 50 m is the are of focus
- Jan 15th UROP response => funds
- Fix scales for the graphs 
   - assume no interference from other networks etc
- Focus on static test results ( turn wifi off, no interference)
- leave for ~ 120 secs
- Python utility that runs iperf computes mean, std dev, for each measurement 
- Wi-fi antennas that support ad-hoc 
- amplify strength, 5 GHz vs 2.4 GHz 
- Report show results what you've done 

## Meeting Notes - Meeting with Professor Levorato and Davide 1/8/20

MOVE AWAY FROM IPERF AND TOWARDS TIMESTAMPED PICTURE/ TEXT BASED DATA PACKETS

VARIANCE OF DELAY,

AUTOMATION OF PICTURES SENDING AND FIND MEANS AND AVERAGES

1 COLLECTION POINT TOPOLOGY 

CONGESTION DUE TO MULTIPLE DEVICES 

- ONE COLLECTION POINT CONNECTED TO DISPLAY DEVICE THROUGH ETHERNET

ADAPTIVE PROTOCOLS TO INFORMATION FLOW 


METRICS:

PICTURES

APPLICATION LAYER

CONNECTIVITY - WHICH PIPELINES ARE ACTIVE 

DELAY 

GPS COORDINATION 

SIMPLE GUI

SELF UPDATING GRAPHS -> GRAFANA 

DISPLAY PICTURES 

HIGHLIGHTED ROUTES - IN THE APPLICATION 

TWO PROJECTS:

ONE PROJECT WITH GRAFANA AND MONGODB -> VISUALIZE GRAPHS ON GUI

AD HOC NETWORK PROJECT


## Meeting Notes - Meeting with Davide 1/16/20

- Wifi analyzer app -> show 2.4 and 5.0 GHz channel usage to detect interference when testing network

- Make application layer ack when testing; get the roundabout time rather than time after packet received

Code:

t1

s.send(pic) # TCP BLOCKING

t2 -> get t2-t1

s.recv()

t6 -> get t6-t1

Next week:

GRAFANA, MONGODB, QUIC

look into antennas: ad-hoc enabled for wifi

## Meeting Notes - Meeting with  Davide 1/23/20
- What Protocols are better than TCP
- Real-Time TCP Protocols
* looking to do better than TCP in terms of transmission for long distances 
* parameters, flow control, etc
* look into issues for end connection/reconnect later
* time limits for packets/buffer flushing etc
* smart segmentation
- look for other connection protocols if not QUIC

Flask python library : Http protocol to submit requests to server using REST API

Real time transport protocol/ real time control protocol

Replication is used for internet real time applications

Use InfluxDB and find out how to dump information from one device to another hosting the database

Look into getting the synchronization of the clocks on the devices in the network
-- microsecond accuracy rather than nanosecond
 
## Meeting Notes - Meeting with  Davide 2/27/20

- Nodes within range -> out of range ; 0-255 draft
- rewrite code in c++ -> python wrapper, RUDP API
- create tests to see performance results
- overall trans. wit interference and transmission attempts
- small LCD able to give power with power bank
- cheap keyboard + mouse combo with usb key and wireless
- send doc to Davide
- always report findings, why things work etc

Dylan/ Haowei

- try different ranges 5m,10m,15m etc
- try different channels (FREQ)
- How to sync computers -> document everything


-PIP Freeze for dependencies

## Meeting Notes - Meeting with  Davide 2/6/20
Meeting notes

Testing

1 hop Test until connection fails

Multihop 
invariant measure is the node in the middle 

Different distances but always have node in the middle
Ie, 30-30, 40-40 etc

Keep track of different metrics as well

Rtt

Retransmissions

Congestion window 

Acks

Network ss command linux -> parse it TCP

-	Retransmissions 

-	Congestion window 

-	Log the sequence numbers (acked packets) (RUDP)

Try to do all metrics that TCP has in ss with RUDP

Get 2d Plot in grafana with points moving (gps coords)


