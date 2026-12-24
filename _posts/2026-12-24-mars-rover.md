---
layout: post
title: "Mars Rover — Olympus Rover Trials"
category: projects
image: "/assets/images/rover.jpg"
image_alt: "Red rover prototype on sandy terrain"
---

![{{ page.image_alt }}]({{ page.image | relative_url }})

As part of the Olympus Rover Trials, our team developed a rover for a simulated Mars sample-return mission at the Airbus Mars Yard in Stevenage.

I implemented waypoint navigation and tested it in Gazebo. I also integrated ROS 2 using Docker, programmed the rover’s actuators in C++ on an ESP32, and tested remote driving on the physical rover using live video from its onboard camera. The waypoint navigation was tested in simulation; the live-video teleoperation was tested on hardware.
