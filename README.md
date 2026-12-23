# Edge Interrupts Lab

Toggling an LED with a button using an interrupt instead of polling, on a TM4C1294XL.

The button is on PA5 with the internal pull-up, so it reads 1 when it's not pressed and 0 when it is. The falling edge triggers `GPIOA_Handler()`, which clears the flag and toggles the LED on PA4. The main loop only does `WFI`.

Most of the work is in `EdgeInterrupt_Init()`, where you set the edge, the priority and the NVIC enable bit. I wrote down in the comments what each bit does, mostly for myself.

There's no debounce, so sometimes one press counts as more than one.

Project file for Keil uVision is `LabEdgeInterrupts.uvprojx`, code is in `MainCode.c`.
