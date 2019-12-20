## Mesh Networks and Routing

### Mesh Networks

Wireless Mesh Networks Design - a survey 

Fault Tolerance and Transmission Delay In Wireless Mesh Networks  

A Survey on Wireless Mesh Networks

On the Relationship between Multicast/Broadcast Throughput and Resource Utilizations in Wireless Mesh Networks

Route Failure Tolerant Multicast In  Mobile Ad Hoc Networks Using Disjoint Minimum Spanning Trees

Optimize Broadcast in Wireless Mesh Network 

Reliable Low Latency Wireless Mesh Networks From Myth to Reality

Wireless Mesh Networks: a survey

### Mesh Routing

Open-Mesh.net BATMAN documentation

Real-world Performance of Current Proactive
Multi-hop Mesh Protocols

A simple pragmatic approach to mesh routing using
BATMAN



## Dynamic Mesh (Dynamic Ad-hoc Networks)

### Dynamic Mesh

[1]  J. Costa-Requena, "Ad Hoc Routing Modeling and Mathematical Analysis," in Mobile Ad Hoc Networks - Current Status and Future Trends. Boca Raton, Florida: Taylor & Francis Group, 2012, ch. 5, pp. 103–148. [Online]. doi:10.1201/b11447

Mathematical modeling of dynamic ad hoc networks		

Routing overhead v. node mobility

M: node mobility

Ω: routing overhead

M1 > M2, ΩP(M1) > ΩP(M2) (5.1.1)

M1 > M2, ΩR(M1) > ΩR(M2) (5.1.2)

M > Mthreshold, ΩP(M) > ΩR(M) ≥ 0  (5.1.3)


End-to-end delay v. node mobility

M: node mobility

D: end-to-end delay					

M1 > M2, DP(M1) > DP(M2) (5.2.1)

M1 > M2, DR(M1) > DR(M2)  (5.2.2)

M > Mthreshold, DP(M) > DR(M) ≥ 0 (5.2.3)

Percentage of package loss v. node mobility

M: node mobility

L: percentage of package loss

M1 > M2, LP(M1) > LP(M2) (5.3.1)		

M1 > M2, LR(M1) > LR(M2) (5.3.2)

M > Mthreshold, LP(M) > LR(M) > 0 (5.3.3) 

Percentage of package loss v. node mobility

M: node mobility

Π: percentage of optimal routes	 	 	 		

M1 > M2, ΠP(M1) < ΠP(M2) (5.4.1)

M1 > M2, ΠR(M1) < ΠR(M2) (5.4.2)

ΠP(M ) > ΠR(M) (5.5.1)

Percentage of package loss v. number of nodes

N: number of nodes

Ω: routing overhead

N1 > N2, ΩP(N1) > ΩP(N2) (5.6.1)

N1 > N2, ΩR(N1) > ΩR(N2) (5.6.2)

ΩP(M, N) ≥ ΩR(M, N) (5.7.1)

End-to-end delay v. number of nodes

N: number of nodes

D: end-to-end delay

N1 > N2, DP(N1) > DP(N2) (5.8.1)

N1 > N2, DR(N1) > DR(N2) (5.8.2)

Percentage of package loss v. number of nodes

N: number of nodes

L: percentage of package loss

N1 > N2, LP(N1) > LP(N2) (5.9.1)

N1 > N2, LR(N1) > LR(N2) (5.9.2)


Percentage of optimal routes v. number of nodes

N: number of nodes

Π: percentage of optimal routes

N1 > N2, ΠP(N1) < ΠP(N2) (5.10.1)

N1 > N2, ΠR(N1) < ΠR(N2) (5.10.2)

[2] B. Sliwa, S. Falten, and C. Wietfeld, “Performance evaluation and optimization of B.A.T.M.A.N. v routing for aerial and ground-based mobile ad-hoc networks,” IEEE Veh. Technol. Conf., vol. 2019-April, pp. 1–7, 2019.

<img src="https://github.com/ericcai9907/Dynamic-Network-Project-Documentation/blob/master/Presentations_Pics/pic1.png" width ="370" height="240">

Simulation parameter in the study

Overview of the field test scenario and its representation within the OMNeT++ simulator for the validation.

Empirically measured channel properties and channel model approximation

Model validation: Comparison of measurements for data rate and delay with simulation results using different channel models

Scalability analysis: Comparison of the resulting PDR with respect to vehicle speed, traffic load and number of streams for the proposed mobility- predictive B.A.T.M.A.N. V and different established protocols (Rural channel)

Performance comparison using DDD mobility for UAV-based plume exploration (Urban channel, 10 UAVs)

Performance comparison for the vehicular network provisioning scenario (Urban channel, 30 vehicles).


[3] E. Kulla, M. Hiyama, M. Ikeda, and L. Barolli, “Performance comparison of OLSR and BATMAN routing protocols by a MANET testbed in stairs environment,” Comput. Math. with Appl., vol. 63, no. 2, pp. 339–349, 2012.


SHIS scenario

Experimental parameters

Throughput

Delay

Package loss

[4] “Channel Sharing Explained: FDMA, TDMA and CDMA”. (October 9, 2012). [Blog] Tait Communications. Available at: https://blog.taitradio.com/2012/10/09/channel-sharing-explained-fdma-tdma-and-cdma/ [Accessed 21 Nov. 2019].

Frequency-division multiple access (FDMA)

The RF (radio frequency) channel is split into several smaller sub-channels.

Time-division multiple access (TDMA)

Instead of splitting the original RF channel into two RF sub-channels, it is instead split into timeslots. The transmitted 
RF frequency is identical in each slot, but each slot is still capable of carrying a separate conversation.

[5] Office of Research, “System and Method for Ad Hoc Network Access Employing the Distributed Election of a Shared Transmission Schedule”. University of California, Santa Cruz. [Online]. Available at: https://techtransfer.universityofcalifornia.edu/NCD/10196.html [Accessed 21 Nov. 2019].

[6] Icom America, “Key Differences between FDMA vs. TDMA Technology”. (December 2, 2014). [Blog] Icom America. Available at: https://blog.icomamerica.com/2014/12/02/key-differences-between-fdma-vs-tdma-technology/
 [Accessed 21 Nov. 2019].

[7] Office of Research, “Advantages and Disadvantages of TDMA and FDMA”. RF Wireless World. [Online]. Available at: https://techtransfer.universityofcalifornia.edu/NCD/10196.html [Accessed 21 Nov. 2019].


|      | Pro                                                                                                           | Con                                                                                                                                                                     |
|------|---------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TDMA | Efficient for a large number of nodes  Higher channel utilization  Efficient reuse of the available bandwidth | Not continuous transmission  Possible collision                                                                                                                         |
| FDMA | Separate bands + continuous transmission  Efficient for constant traffic & fewer nodes                        | Frequencies are (semi)permanently allocated  Wastes frequency resources  Less effective for changing traffic & more nodes  Need receiver/transmitter for each frequency |


