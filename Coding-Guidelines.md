# Coding Guidelines

## Naming Convention
#### Files
* Capitalize the first letter of every word
  *  Ex. StepperMotor
* Each unique file name (class) will have corresponding .c and .h files
  * .h file will contain all function prototypes and will have the corresponding doxygen comments
    * Ex. StepperMotor.h will contain prototypes for all functions in StepperMotor.c
  * .c file will contain all function definitions and single line comments describing the code
    * Ex. StepperMotor.c will contain definitions for all prototypes in StepperMotor.c

#### Functions
* every function will be formulated like:
  * (file name_(function name)
    * Ex. StepperMotor_StepForward()
* The first letter of each word will be capitalized

#### Variables
* Every pointer variable will be named with a lowercase ‘p’ as the first letter
  * Ex. for a pointer to a Bolus Dose stack pointer
    * pBolusDoseStack
* Every global variable will be named with a lowercase ‘g’ as the first letter
  * Ex. gStepperMotor_GlobalPosition

## Commenting Convention
#### [Doxygen Comments](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html)
#### Non-API Comments
* Do not let single line comments exceed code boundaries
* Include an extra space before starting comments after the “/*” or “//”
