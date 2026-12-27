---
title: 'VHDL Simple Testbench and Design-Under-Test'
description: 'EDA Playground Simulation Example'
pubDate: 'Jul 22 2022'
---

Tutorial on setting up a VHDL Simulator example.

I have been working as a VHDL designer and just wanted to share a few examples on getting started with FPGAs. I always thought that this site called [NANDLAND](https://nandland.com/
) was a great way to start learning about FPGAs and gets you to start coding right away.

In this example, I go over the example that Russell Merrick provided that shows different ways to blink an LED.

One interesting thing that I never realized is that when you login to EDA Playground, you can actually save your example design for others to view and simulate right away. I have been trying to mentor my nephew through the process and sometimes feels like setting up basic tools ends up taking the most time/overhead in the learning process so I think this will save us time by defaulting this example. 

Launch EDA Playground Tutorial
1. Select Published Playgrounds in the top-left corner and search for Blink LED FPGA Example:
![EDA Search Playground](../../assets/eda_playground.png)
2. Click on the Blink LED FPGA Example. This will open up the Design Under Test (DUT) and Testbench Example
3. Select Run
4. EP Wave should display example design ![EDA Playground Wave](../../assets/epwave_led.png)

What are we seeing?
EDA Playground shows two files. The one on the right is the Design-Under-Test and the left side is the actual Testbench.

Design-Under-Test (DUT)
This is basically your design. The design tutorial_led_blink overall has 4 processes that Blink an LED at different rates.
The example provided in NANDLAND ends up designing for 25MHz clock with the goal of having the LED blink every 1 sec., 100ms, 20ms, and 10ms.
There is a mux that chooses between four options based on two switches that are on the devkit.

DUT Adjustments for Simulation
The problem with these values is that most free simulators limit the amount of data/signals you can capture. 
Questa seemed happy with 10ms but actually starts crashing at around 83usec so there is a limitation of how much data you can capture.
I ended up making adjustments to test each case every 10usec to be able to view in EP Wave.

Testbench
The testbench was adjusted to run at a 100MHz clock to be able to fit more data and tests every case.



