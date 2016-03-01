## Registers
#### LPC_SC
| Register      | Name                          | Description                                |
| ------------- |:-----------------------------:|:------------------------------------------ |
| PCONP         | Power Control for Peripherals | Set the appropriate pin to turn on power to timers<br><br>PCONP Register<br>Timer0 - Pin 1<br>Timer1 - Pin 2<br>Timer2 - Pin 22<br>Timer3  |
| PCLKSEL       | Periphrial Clock Selection    | Set the appropriate pin to set PCLK for timers<br><br>PCLKSEL0 Register<br>Timer0 - Pin 2<br>Timer1 - Pin 4<br><br>PCLKSEL1 Register<br>Timer2 - Pin 12<br>Timer3

#### LPC_TIM
| Register      | Name                          | Description                                |
| ------------- |:-----------------------------:| ------------------------------------------:|
| IR            | Interrupt Register            |
| TCR           | Timer Control Register        |
| TC            | Timer Counter                 |
| PR            | Prescale Register             |
| PC            | Prescale Counter              |
| MCR           | Match Control Register        |
| MR0-3         | Match Register 0-3            |
| CCR           | Capture Control Register      |
| CR0-1         | Capture Register 0-1          |
| EMR           | External Match Register       |
| CTCR          | Count Control Register        |
