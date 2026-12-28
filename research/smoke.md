# Smoke Simulation · Seeing time in a layer

[Studio](../README.md) / [Case studies](../case-studies/README.md)

An STL file tells you the shape of a part. It does not tell you which laser reaches a point first, or how far a plume might travel before a neighbouring point is exposed.

I built a C++20 experiment to explore those questions. A synthetic cylinder keeps the geometry simple enough that a change in the picture can be traced back to the scan plan rather than a complex part.

![Cropped views of a single simulated layer as two lasers scan the cylinder, at 5, 20 and 35 milliseconds](../assets/experiment.png)

## A small experiment

Hold the cylinder and sampling density fixed. Compare a left-to-right pass with a split across two laser fields. Simply selecting two lasers does not mean the chosen strategy will use both.

| Same first layer | Left-to-right | Equal-area |
|---|---:|---:|
| Laser programs with work | 1 | 2 |
| Modelled events | 308 | 308 |
| Frames at 5 ms intervals | 15 | 7 |

The pictures are cropped from the two-laser run. Frame count is a property of the simulated schedule and sampling interval, not a wall-clock performance benchmark. It does not establish that a physical machine prints twice as fast.

## Engineering scope

Mesh reading, slicing, scan strategies, time-ordered events, visualisation, desktop tools and automated checks. The project uses CMake, OpenCV, Qt and GoogleTest. A Linux release build passed 100 software tests.

**Limit:** this is a simplified visual model with prescribed drift and spreading, not validated fluid dynamics, process qualification or machine control.
