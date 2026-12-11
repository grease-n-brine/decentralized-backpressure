# decentralized-backpressure

A simulation of packet routing on a bounded-buffer 2D grid. The project studies whether congestion control can emerge from local queue-length comparisons and local forwarding rules without a central scheduler.

## Objective

Compare greedy shortest-distance routing with decentralized backpressure routing. The simulation measures throughput, queue occupancy, packet delay, source rejection, and congestion under different offered loads.

## Implementation

- A 15 × 15 grid of bounded packet queues
- Greedy and backpressure routing policies
- Source packet injection and sink delivery
- Queue, throughput, and delay measurements
- Policy and offered-load comparisons
- Occupancy heatmaps and congestion animation
- Packet-accounting and capacity invariant checks

