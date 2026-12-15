# Autonomous IR Beacon Robot

A robot built and programmed by a team of 6 for San José State University's Introduction to Engineering course. It finds a red infrared beacon and turns it off, then finds a green beacon and pushes it out of the arena, all on its own.

## Results

| Run | Time |
| --- | --- |
| 1 | 27.2 s |
| 2 | 28.0 s |
| **Best** | **15.6 s** |

Our best run was the **second-fastest in the class**, 0.3 seconds behind first place. The robot weighed 2.275 kg.

## How it works

### Mechanical
- Lightweight, compact chassis with small wheels for speed and control
- An arm that presses the button on top of a beacon to turn it off
- Two metal rods at the front to trap and push the green beacon
- Sensors mounted at the front for beacon detection, plus an ultrasonic sensor for leaving the arena

### Electrical
We soldered an **infrared receiver board** that detects the beacons' signals:
- 8 photodetectors covering a 100° field of view
- Transistors that amplify and switch the detector signals
- LEDs that show which detectors are active, the sensitivity setting, and the frequency tuning
- A fuse to protect the board

We tested the board by moving a beacon in front of it and checking that a pointer on a motor turned toward the beacon.

### Software
The program moves through four stages:

1. **Find red:** raise the arm, read all photodetectors, pick the strongest signal, and drive toward it
2. **Turn off red:** lower the arm to press the beacon's button, then read the detectors again to confirm it's off
3. **Find and capture green:** switch to the green beacon's frequency, drive toward the strongest signal, and lower the arm to trap the beacon
4. **Exit the arena:** turn toward the exit and drive forward in short steps, using the ultrasonic sensor to avoid crashing

## Problems we solved

- **Arm over-rotating:** the first arm could turn past 180°, so we added a rod to stop it
- **Button not pressing fully:** the arm tip had several loose pieces, so we replaced them with a single metal piece
- **Robot didn't register the button press:** restructured the code's checks
- **Green beacon not detected:** adjusted the ambient light level setting
- **Slow exit:** moved the ultrasonic sensor to the front and updated the code to match

## What we'd do next

Use a lighter frame and fewer metal parts, and test other ways to grab the beacon to get faster times.
