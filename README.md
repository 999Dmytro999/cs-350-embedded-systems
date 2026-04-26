# CS 350 Portfolio Artifact Reflection

## Selected Artifacts
For this portfolio submission, I selected the following two artifacts from this course:

1. **Thermostat.py**
2. **Thermostat_StateMachine_Diagram.pdf**

I chose these artifacts because they best represent the skills I developed in emerging systems architectures and technologies. Together, they show my ability to design, implement, and document an embedded system that integrates multiple hardware and software components.

## Project Summary
The main project in this course was the development of a smart thermostat prototype. The goal was to create a working embedded system that could read room temperature from a sensor, display useful information on an LCD screen, respond to button inputs, control LEDs to represent heating and cooling behavior, and send status data through UART to simulate communication with a server. This project solved the problem of building a low-level thermostat prototype that could later be expanded into a cloud-connected product.

## What I Did Particularly Well
One of the strongest parts of my work was integrating multiple peripherals into one system. I used I2C for the temperature sensor, GPIO for the buttons and LEDs, UART for simulated server communication, and the LCD for user feedback. I also think I did well in organizing the thermostat logic with a state machine. This made the code easier to follow and helped keep the system behavior clear across the off, heat, and cool states.

## Where I Could Improve
One area where I could improve is testing and debugging efficiency. In embedded systems, small wiring issues or device configuration problems can take time to find, so I would like to become faster and more systematic when troubleshooting hardware and software together. I could also improve the polish of the user interface and expand the thermostat logic further.

## Tools and Resources Added to My Support Network
Through this project, I added several useful tools and resources to my support network. These include hardware documentation, Python libraries for embedded development, debugging through console output, and structured state machine design. I also became more comfortable using technical guides, module resources, and testing scripts to verify functionality step by step.

## Transferable Skills
The skills from this project that are especially transferable are working with hardware interfaces, writing code that interacts with peripherals, debugging systems with both hardware and software components, and organizing logic through state machines. These skills will transfer well to future embedded systems projects, IoT work, and other software courses that require careful design and testing.

## Maintainability, Readability, and Adaptability
I made this project maintainable, readable, and adaptable by separating the logic into clear functions and classes, using meaningful names, and keeping the state machine structure organized. I also used comments to explain important parts of the code and wrote the system in a way that could be extended later. For example, the thermostat prototype could be expanded in the future to support Wi-Fi communication and cloud integration.

## Repository Contents
This repository includes:
- `Thermostat.py`
- `Thermostat_StateMachine_Diagram.pdf`

These artifacts represent my work in embedded systems design, peripheral integration, and system-level problem solving.
