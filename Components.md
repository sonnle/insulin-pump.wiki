# Overview
Our goal is to try to make everything as module as possible.

## [[Control]]
* This is where the main function of the code lies

## [[Stepper Motor]]
* This section contains the code that moves the linear actuator
* Stepper Motor also contains Timer1, which determines the speed of rotation

## [[Basal]]
* This section contains the code that determines waiting time in between insulin dosages, Timer0

## [[Bolus]]
* This section contains the code that allows for an external interrupt, EINT3, that is used for bolus dosages

## [[Glucometer]]
* This section contains the code that takes a reading from the glucometer and determines the glucose level

## [[LCD]]
* LCD displays information provided from the other sections

## [[Warnings]]
* The user is informed of various stages of the insulin pump by the use of warnings
* LEDs and Speaker are the two types of warnings that are used in the project

