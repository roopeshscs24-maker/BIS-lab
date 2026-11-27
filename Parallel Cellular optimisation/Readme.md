Research Paper
Research Paper Title: A Cell-Based Distributed-Coordinated Approach for Network-Level Signal Timing Optimization

Authors: Mehrzad Mehrabipour and Ali Hajbabaie

Published: 21 June 2017

Journal: Computer-Aided Civil and Infrastructure Engineering

Volume: 32, Issue 7, Pages 599–616

DOI: 10.1111/mice.12272

Research Paper: Read Research Paper – Wiley Online Library

The paper proposes a distributed-coordinated approach for optimising traffic signal timings across interconnected urban intersections. The network-level optimisation problem is divided into smaller intersection-level problems, which coordinate with neighbouring intersections to improve traffic flow and reduce computational complexity. The approach considers queue lengths and aims to maximise intersection throughput.
Problem Statement: Optimal Traffic Signal Timing Using Parallel Cellular Optimization
Consider an urban traffic management system with the following characteristics:
- 10 interconnected road intersections in a city.
- Each intersection has four traffic directions: North, South, East and West.
- Each intersection is equipped with traffic signals.
- Traffic density varies depending on the time of day.
- Vehicles arrive at intersections at different rates.
- Each traffic signal has a minimum and maximum green-light duration.
- Traffic congestion at one intersection may affect neighbouring intersections.
- Emergency vehicles must receive priority when approaching intersections.
- The system must dynamically determine optimal green-light durations to minimise vehicle waiting time and traffic congestion.
The Parallel Cellular Optimization algorithm divides candidate traffic signal configurations into multiple cells. Each cell explores different signal timing combinations and exchanges information with neighbouring cells to identify better solutions.
Objective
Optimise traffic signal timings using Parallel Cellular Optimization to minimise average vehicle waiting time, traffic congestion and queue lengths while ensuring safe traffic signal operation.

The objective function can be represented as:
[min F(X)=w_1W+w_2Q+w_3C]
Where:
- (W) = Average vehicle waiting time.
- (Q) = Total vehicle queue length.
- (C) = Traffic congestion penalty.
- (w_1,w_2,w_3) = Weight parameters.
