Let’s now see how interrupts are handled in SDCC.

The microcontroller has three timers. The original firmware uses Timer 0 in order to implement the delay routine. It programs this timer to work in Mode 1. In this mode, the TH0:TL0 registers contain a 16-bit counter which is incremented every 12 ticks of the system clock running at 12MHz (in other words, each microsecond).

Note that if we used the full capability of the 16-bit timer counter and used the timer interrupt as a completion signal, we could measure delays of up to 6.5 milliseconds. This is way too short, so we resort to counting interrupts. For convenience, we arrange it so that a timer interrupt happens each millisecond while the timer is running.

The delay routine accepts as argument an 8-bit unsigned number of milliseconds, stores in a variable, sets the timer count to −1000, and enables the timer. After that, it waits until the delay count becomes 0. Meanwhile, the timer interrupt service routine gets called whenever the timer count overflows, decrements the delay count (if not already zero), and resets the timer to −1000. (The hexadecimal for −1000 in two’s complement code is `0xFC18`.)

The 8-bit size for the delay count means we are limited to delays of up to 255 milliseconds, or roughly ¼s. For larger delays, we can call `delay(250)` two, three or four times.

To illustrate that the timer works, we will blink the middle LED with a period of 500 milliseconds.

(Note: Starting here, I will only list changes from the base scratch program in [[SDCC03. Pin I/O]] which, depending on the state of DIP switch 4, either executes the main program, or just reboots into DFU mode. Do <em>not</em> omit that last part, or you won’t be able to reflash your device without a hard reset! The complete, compilable sources can be found on the [`sdcc` branch][sdcc].)

[sdcc]: https://github.com/yurivkhan/teck/commits/sdcc

```c
[…]
#include <8051.h>

volatile unsigned char delay_count;

void timer_isr(void) __interrupt(1) __using(1)
{
	TR0 = false;
	if (delay_count)
	{
		--delay_count;
		TL0 = 0x18;
		TH0 = 0xFC;
		TR0 = true;
	}
}

void delay(unsigned char ms)
{
	TR0 = false;
	delay_count = ms;
	TL0 = 0x18;
	TH0 = 0xFC;
	TR0 = true;
	while (delay_count) {}
}

int main(void)
{
	if (nDIP4)
	{
		reboot_to_isp();
	}
	TMOD = T0_M0; /* Set timer 0 to mode 1 — 16-bit counter */
	PT0 = true;   /* Set timer 0 interrupt to high priority */
	ET0 = true;   /* Enable timer 0 interrupt */
	EA = true;    /* Enable interrupts */
	while (true)
	{
		nLED2 = true;
		delay(250);
		nLED2 = false;
		delay(250);
	}
}
```