# Edge Interrupts Lab

Press a button, toggle an LED. Everybody has done it with `digitalRead()` in a loop. This one does it with an interrupt, straight on the registers of a TM4C1294XL, and the processor sleeps in between like the rest of us would like to.

## How it works

| Pin | Job |
|---|---|
| PA5 | Button, input with the internal pull-up |
| PA4 | LED, output |

1. The falling edge on PA5 raises the interrupt of Port A.
2. `GPIOA_Handler()` clears the flag and toggles the LED.
3. `main()` waits with `WFI` and does nothing else. My favourite kind of main.

The interesting part is `EdgeInterrupt_Init()`: edge or level, one edge or both, rising or falling, arming the pin, and then the priority and the enable bit in the NVIC. Forget one of them and nothing happens, without any error message. Ask me how I know.

There is no debouncing, so a cheap button may count one press as three.

## Build it

Open `LabEdgeInterrupts.uvprojx` in Keil uVision, build and flash. The code is in `MainCode.c`.
