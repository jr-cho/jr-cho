<div align="center">

# Joshua Gottus

<samp>robotics, embedded, and security</samp>

[jr-cho.com](https://jr-cho.com) &nbsp;·&nbsp;
[linkedin](https://linkedin.com/in/jr-cho) &nbsp;·&nbsp;
[github](https://github.com/jr-cho)

<samp>now: building the SECON27 stock car robot</samp>

</div>

<img src="./hd-about.svg" width="620" alt="about"/>

> C and C++ on microcontrollers, autonomy on top.<br>
> Small hardware that has to work on the first try.

Software Lead on Florida Polytechnic's IEEE SoutheastCon hardware<br>
team. Computer Science with a concentration in cybersecurity.

<img src="./hd-competition.svg" width="620" alt="competition"/>

**[SECON27](https://github.com/jr-cho/SECON27)** &nbsp;·&nbsp; `ros2` `python` &nbsp;·&nbsp; <samp>current, c++ next</samp><br>
Fully autonomous robot for the SoutheastCon 2027 stock car race.<br>
Three laps on a 4x8 ft oval, one pit stop to swap tires, a school<br>
flag raised on the last lap, no external control once it starts.<br>
ROS 2 nodes handle the camera, AprilTag and lane perception, pit<br>
stop and race planning, tested in a Gazebo sim of the field.

**[SECON26](https://github.com/jr-cho/SECON26)** &nbsp;·&nbsp; `c` `c++` `python`<br>
Ground robot and micro UAV for the SoutheastCon 2026 lunar rescue.<br>
The robot runs embedded C on a Raspberry Pi through four antenna<br>
tasks. The 250 g ESP32 UAV reads their LED colors and sends them<br>
over an IR link to a photodiode ground station.

<details>
<summary><samp>system diagram</samp></summary>

```mermaid
flowchart TD
  A["ground robot<br>raspberry pi · embedded C"]
  B["four antenna tasks"]
  C["antenna LEDs"]
  D["micro UAV<br>250 g · ESP32"]
  E["photodiode<br>ground station"]

  A -->|motors and servos| B
  B --> C
  C -->|color read| D
  D -->|IR link| E
```

</details>

<img src="./hd-projects.svg" width="620" alt="projects"/>

**[AeroLink](https://github.com/jr-cho/AeroLink)** &nbsp;·&nbsp; `python` `typescript` `docker` &nbsp;·&nbsp; <samp>2026 AI hackathon</samp><br>
Predicts air traffic and suggests routes for eVTOL air taxis along<br>
Central Florida's planned aerial highways. LightGBM predicts arrival<br>
times, conformal prediction wraps each ETA in a calibrated window,<br>
and plain code ranks routes by time plus a congestion penalty.

**[ml-network-anomaly-detection](https://github.com/jr-cho/ml-network-anomaly-detection)** &nbsp;·&nbsp; `python` `jupyter` &nbsp;·&nbsp; <samp>research</samp><br>
Reproduces a DoS detection study on NSL-KDD and KDDCup'99, KNN and<br>
Naive Bayes on eight correlation-picked features, then tests a<br>
decision tree, random forest and SVM against attack types held out<br>
of training. Digital Forensics course, with Ethan Barron.

<details>
<summary><samp>four smaller ones</samp></summary>

<br>

**[cman](https://github.com/jr-cho/cman)** &nbsp;·&nbsp; `shell`<br>
C project manager and build orchestrator. Scaffolds a project,<br>
wires up the build, and drives it from one command instead of a<br>
pile of CMake invocations you retype every time.

**[bump-arena-allocator](https://github.com/jr-cho/bump-arena-allocator)** &nbsp;·&nbsp; `c11` `cmake`<br>
Bump allocator in C11. An allocation is a pointer add and a bounds<br>
check. It moves one offset forward and never frees a single object.<br>
Reclaim the whole block at once with `arena_reset`.

**[XRP-IEEE-Code](https://github.com/jr-cho/XRP-IEEE-Code)** &nbsp;·&nbsp; `micropython`<br>
Obstacle-avoiding rover on the XRP kit. Drives straight, backs off<br>
and turns when the rangefinder sees something close, and tracks its<br>
own position from encoders and IMU heading.

**[CV-Color-Tracker](https://github.com/jr-cho/CV-Color-Tracker)** &nbsp;·&nbsp; `python`<br>
Tracks a color in a live camera feed. Built to try out ways of<br>
reading the LED indicators on the SoutheastCon 2026 antenna tasks<br>
before that code moved onto the robot.

</details>

<img src="./hd-stack.svg" width="620" alt="stack"/>

<samp>embedded &nbsp; c &nbsp; c++ &nbsp; esp32 &nbsp; raspberry pi</samp><br>
<samp>robotics &nbsp; ros 2 &nbsp; gazebo &nbsp; motor and servo control &nbsp; i2c &nbsp; ardupilot &nbsp; px4 &nbsp; ir comms &nbsp; computer vision</samp><br>
<samp>security / ml &nbsp; python &nbsp; scikit-learn &nbsp; lightgbm &nbsp; jupyter &nbsp; network forensics</samp><br>
<samp>systems &nbsp; linux &nbsp; cmake &nbsp; make &nbsp; docker &nbsp; podman &nbsp; git &nbsp; github runners</samp><br>
<samp>also &nbsp; python &nbsp; go &nbsp; typescript &nbsp; nix</samp><br>
<samp>editor &nbsp; neovim &nbsp; tmux</samp>
