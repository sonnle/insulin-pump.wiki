## Table of Contents
#### [Registers](#register)
#### [Interrupt Handlers](#interrupt)
#### [Sample Timer0 Set-Up](#sample)


<a name="register"/>
## Registers
#### LPC_SC
| Register      | Name                          | Description                                |
| ------------- |:-----------------------------:|:------------------------------------------ |
| PCONP         | Power Control for Peripherals | Set the appropriate pin to turn on power to timers<br><br>PCONP Register - [Bit to Enable]<br>Timer0 - PCONP[1]<br>Timer1 - PCONP[2]<br>Timer2 - PCONP[22]<br>Timer3 - PCONP[23]  |
| PCLKSEL       | Periphrial Clock Selection    | Set the appropriate pins to set the clock for timers<br><br>PCLK Register Values<br>"00" - CCLK / 4<br>"01" - CCLK<br>"10" - CCLK / 2<br>"11" - CCLK / 8<br><br>PCLKSEL0 Register - [Bits to Set]<br>Timer0 - PCLKSEL0[3:2]<br>Timer1 - PCLKSEL0[5:4]<br><br>PCLKSEL1 Register - [Bits to Set]<br>Timer2 - PCLKSEL1[13:12]<br>Timer3 - PCLKSEL1[15:14]

#### LPC_TIM
| Register      | Name                          | Description                                      |
| ------------- |:-----------------------------:| :----------------------------------------------- |
| IR            | Interrupt Register            | Read - Identify which interrupts are occurring<br>Write - Clears out interrupts | 
| TCR           | Timer Control Register        | Used to control TC register<br>TC[0]<br>0 - Disable counting<br>1 - Enable counting<br><br>TC[1]<br>0 - Resumes counting operations<br>1 - Reset and stop counting until reset to 0 |
| TC            | Timer Counter                 | Register that is incremented every PR + 1 cycles |
| PR            | Prescale Register             | Write value to PR[31:0] to indicate number of PC counts for TC increment |
| PC            | Prescale Counter              | Register that is incremented on each PCLK cycle up to PR then is<br>reset and increments TC |
| MCR           | Match Control Register        | MCR Register Values - [Set bit to enable feature]<br> MCR[0] - Interrupt Generation<br>MCR[1] - TC Reset<br>MCR[2] - Stop counting after interrupt |
| MR0-3         | Match Register 0-3            | Compare to MR0 and do according actions identified in MCR |
| CCR           | Capture Control Register      | The CCR controls which edges of the capture inputs are used to load the Capture Registers and whether or not an interrupt is generated when a capture takes place |
| CR0-1         | Capture Register 0-1          | CR is loaded with the value of TC when there is an event on the CAPn.n input |
| EMR           | External Match Register       | External Match Register. The EMR controls the external match pins MATn.0-3
| CTCR          | Count Control Register        | The CTCR selects between Timer and Counter mode, and in Counter mode selects the signal and edge(s) for counting |

<a name="interrupt"/>
## Interrupt Handlers
```C
NVIC_EnableIRQ(TimerN_IRQn); // Enables IRQ for TimerN
void TIMERN_IRQHandler(void)
{
    // Service routine for TimerN IRQ, insert what to do here
} 
```
<a name="sample"/>
## Sample Timer0 Set-Up
```C
LPC_SC->PCONP |= 1 << 1; // Power up Timer0
LPC_SC->PCLKSEL0 |= 1 << 2; // Timer0 PCLK = CCLK
LPC_TIM0->PR = 1 << 2; // Every 4 PCLK cycles, TC is incremented
LPC_TIM0->MR0 = 1 << 8; // When TC = 256 match on MR0
LPC_TIM0->MCR |= 3 << 0; // Interrupt and Reset on match on MR0
NVIC_EnableIRQ(TIMER0_IRQn);
```
