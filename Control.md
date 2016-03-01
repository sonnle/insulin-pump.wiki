#### Functions
Control contains the main function of the project as well as other functions that are called.

```c
int main(void);
```
* All timers, GPIO, and global variables are initialized
* `while(1);`
 * The LCD is updated
 * Switch case evaluates `gControl_GlobalState` to determine the status of the insulin pump 
```c
void Control_LEDInitiate(void);
```
* Sets pins P1.28, P1.29, P1.31, P2.2, P2.3, P2.4, P2.5, P2.6 as outputs
```c
void Control_LEDClear(void);
```
* Clears out the LED's that are used for Basal, Bolus, Backward, Syringe (Empty and Full)
```c
void Control_LEDClearAll(void);
```
* Clears out all the LED's in `Control_LEDClear()` as well as the three warning (20%, 10%, and 5%) LED's
```c
void Control_ClockInitiate(void);
```
* Powers on Timer0/1/2/3
* Select the clocks for Timer0/1/2/3 to CCLK
```c
void Control_DosageReset(void);
```
* Resets dosage signals