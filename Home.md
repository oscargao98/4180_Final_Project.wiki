# Smart Desk Gardening Solution

**Team Members: Yuyan Oscar Gao and Zechuan Ding**

**Georgia Institute of Technology**

![](https://github.com/oscargao98/4180_Final_Project/blob/main/final_assemble.jpg)
Final assemble of the device.

- [Smart Desk Gardening Solution](#smart-desk-gardening-solution)
  * [Project Idea](#project-idea)
  * [Parts List:](#parts-list-)
  * [Schematic and Connection Guide](#schematic-and-connection-guide)
  * [Source Code](#source-code)
  * [Videos Demos and Presentation](#videos-demos-and-presentation)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Project Idea
This is a picture of an Epipremnum(a.k.a, Devil's Ivy) that we bought from Ikea to serve as the model for our project's demonstration.
![A picture of an epipremnum that we just bought from Ikea.](https://github.com/oscargao98/4180_Final_Project/blob/main/green's_new_home_small.jpg)

We love our desk plants: They make our room prettier, and they make us feel good when we look at them. However, sometimes we're simply too busy to spend time taking care of our green friends, because let's face it: If we had more time, we'd get a dog instead. Nevertheless, plants are living things so it deserves our love, or, our smart device's love.

Our idea for the ECE-4180(Fall 2020)'s final project is to build a smart desk gardening solution. This is a smart machine that takes care of user’s indoor plant. It is an automated device that it controlled by an Mbed microcontroller. It blocks direct sunlight when the ambient light level is too intense, and provide additional light when there's not enough sunlight. It has a water level sensor attached to a water container. When the water level is low, it alerts the homeowner by sounding an alarm and light up a warning light, urging them to refill. It senses the soil moisture level twice a day: When the moisture level is low, it waters the plant by controlling a pipe attached to the water container. It has an easy-to-use user interface consisted of a LCD screen and six pushbuttons, which displays the environmental values (light level, soil moisture level, and water level) and allows users to set desired light level and moisture level based on the species of their plant.

## Parts List:

Electronics:
* Mbed LPC1768, https://www.sparkfun.com/products/9564
* LCD Display: uLCD-144G2, https://www.sparkfun.com/products/11377
* Water Level Sensor: https://www.amazon.com/ARCELI-Sensor-Droplet-Detection-Arduino/dp/B07BP7B9TR
* Soil Moisture Sensor: SEN-13322, https://www.sparkfun.com/products/13322
* Ambient Light Sensor: TEMT-6000, https://www.sparkfun.com/products/8688
* LED Array: Adafruit NeoPixel NeoMatrix 8x8, https://www.adafruit.com/product/1487
* Red LED: https://www.sparkfun.com/products/10632
* 6 Pushbuttons: https://www.sparkfun.com/products/97
* Speaker: https://www.sparkfun.com/products/11089
* Resistors: 330ohm, https://www.sparkfun.com/products/14490
* Jumper Wires(M/M and M/F): https://www.sparkfun.com/products/124, https://www.sparkfun.com/products/12794

Non-electronics:
* A desk
* A mini-shelf
* A water container
* A plant

## Schematic and Connection Guide

![](https://github.com/oscargao98/4180_Final_Project/blob/main/sch.jpg)
Schematic drawn with Fritzing.





|=Column 1 |=Column 2 |=Column 3 |
|Some text | in a     | table    |

## Source Code
All Source Code is included in this repository. Run it by importing into the MBed Cloud Compiler.

Source code is also published in the Mbed cloud community, (link)

## Videos Demos and Presentation

Demonstration (5min): YT link

Presentation (5min): YT link






