# Software

## Overview
Our goal is to implement a real-time software controller to simulate an Insulin Pump.  The project will be written in C, using many pre-defined ARM/LPC17xx libraries as a starting point.

#### Primary Goals
* Interface MCB Development Board with Linear Actuator using GPIO
* Interface Linear Actuator with Syringe
* Implement Functional Basal Dose (*Continuous Dose Over Time*)
* Implement Functional Bolus Dose (*One Time User-Initiated Dose*)
* Implement Security Features that apply as specified in [Security Requirements](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3262707/)

#### Secondary Goals
* Interface MCB1700 with Continuous Glucose Monitor using GPIO
* Implement Security Features that apply to the additional feature

#### LPC17xx Specifics 
* [[GPIO]]
* [[Timers]]
* [[Imports]]

#### Software Specifics
* [[Coding Guidelines]]
* [[State Machine]]
* [[Components]]