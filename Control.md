#### Define

#### Enum
```c
typedef enum {None_Status, Basal_Status, Bolus_Status, Backward_Status, Wait_Status} STATUS;
```
* Used to represent the type of actuation occuring
<br>
<br>
```c
typedef enum {None_State, Administration_State, Empty_State, Full_State} STATE;
```
* Used to represent the state of the insulin pump
<br>
<br>
```c
typedef enum {None_Remaining, Basal_Remaining, Bolus_Remaining} REMAINING;
```
* Used to indicate whether or not there is remaining insulin in the syringe
<br>
<br>

#### Functions
Control contains the main and various functions of the project.

```c
int main(void);
```
* All timers, GPIO, and global variables are initialized
* `while(1);`
 * The LCD is updated
 * Switch case evaluates `gControl_GlobalState` to determine the status of the insulin pump 
<br>
<br>
```c
void Control_LEDInitiate(void);
```
* Sets pins P1.28, P1.29, P1.31, P2.2, P2.3, P2.4, P2.5, P2.6 as outputs
<br>
<br>
```c
void Control_LEDClear(void);
```
* Clears out the LED's that are used for Basal, Bolus, Backward, Syringe (Empty and Full)
<br>
<br>
```c
void Control_LEDClearAll(void);
```
* Clears out all the LED's in `Control_LEDClear()` as well as the three warning (20%, 10%, and 5%) LED's
<br>
<br>
```c
void Control_ClockInitiate(void);
```
* Powers on Timer0/1/2/3
* Select the clocks for Timer0/1/2/3 to CCLK
<br>
<br>
```c
void Control_DosageReset(void);
```
* Resets dosage signals