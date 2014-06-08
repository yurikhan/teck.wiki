In the next part we will start using the functionality specifically provided by our microcontroller, the Megawin MG84FL54BD. It has quite a few special function registers (SFRs) about which SDCC’s standard headers know nothing. So we will need to list them. We will create a special header file for that.

Megawin’s SFRs come in two varieties. There are ordinary SFRs located in the direct addressable memory at 0x80 through 0xFF; and there are USB SFRs at extended memory addresses 0xFF00 through 0xFFFF.

Many registers are bit masks (with each bit having separate meaning), and a few are bit-addressable (the controller can access an individual bit without using bitwise operations).

The syntax for a direct SFR is:

```c
__sfr __at(0xD5) KBPATN;
```

(It is technically a bit mask register, but its bits don’t have individual names in the manual so we don’t bother.)

For a bit mask register, we want to define symbolic constants for each significant bit:

```c
__sfr __at(0xAD) AUXIE;
enum { EUSB = 0x80, ETWSI = 0x40, EKB = 0x20, ESPI = 0x01 };
```

For a bit-addressable registers, SDCC provides a mechanism of giving names to each individual bit:

```c
__sfr __at(0xE8) P4;
__sbit __at(0xE8) P4_0;
__sbit __at(0xE9) P4_1;
__sbit __at(0xEA) P4_2;
__sbit __at(0xEB) P4_3;
```

For xdata SFRs, there is no special syntax in SDCC. So we need to declare them as absolute address xdata variables, with a `volatile` qualifier so that the optimizer does not meddle with them:

```c
volatile unsigned char __xdata __at(0xFFC0) DCON;
```

USB SFRs can also be bit mask registers.

But it’s a bit tiring to type out all this boilerplate so let’s employ some preprocessor magic. We would like the following syntax:

```c
SFR(0xD5, KBPATN); // byte SFR
SFR_(0xAD, AUXIE, EUSB, ETWSI, EKB, _, _, _, _, ESPI); // bitmask SFR
BIT_SFR(0xE8, P4, _, _, _, _, P4_3, P4_2, P4_1, P4_0); // bit-addressable SFR
XSFR(0xFFD8, UADDR); // byte xdata SFR
XSFR_(0xFFC0, DCON, _, _, _, SRWKP, EP3DIR, _, _, _); // bitmask xdata SFR
```

To achieve this, we define a few macros. The easy ones:

```c
#define SFR(address, name) __sfr __at(address) name
#define XSFR(address, name) volatile unsigned char __xdata __at(address) name
```

Bit masks:

```c
#define BITS(b7, b6, b5, b4, b3, b2, b1, b0) \
	enum { b7 = 0x80, b6 = 0x40, b5 = 0x20, b4 = 0x10, \
		b3 = 0x08, b2 = 0x04, b1 = 0x02, b0 = 0x01 }
#define SFR_(address, name, b7, b6, b5, b4, b3, b2, b1, b0) \
	SFR(address, name); \
	BITS(b7, b6, b5, b4, b3, b2, b1, b0)
#define XSFR_(address, name, b7, b6, b5, b4, b3, b2, b1, b0) \
	XSFR(address, name); \
	BITS(b7, b6, b5, b4, b3, b2, b1, b0)
```

Bit-addressable:

```c
#define BIT_SFR(address, name, b7, b6, b5, b4, b3, b2, b1, b0) \
	SFR(address, name); \
	__sbit __at(address) b0; \
	__sbit __at(address + 1) b1; \
	__sbit __at(address + 2) b2; \
	__sbit __at(address + 3) b3; \
	__sbit __at(address + 4) b4; \
	__sbit __at(address + 5) b5; \
	__sbit __at(address + 6) b6; \
	__sbit __at(address + 7) b7
```

Now we only have to define the magic underscore “don’t care” macro. We want it to expand each time into a unique unused identifier. Luckily, the SDCC compiler has an extension macro `__COUNTER__` just for this purpose.

```c
#define CATENATE(a, b) a ## b
#define UNUSED(x) CATENATE(UNUSED_, x)
#define _ UNUSED(__COUNTER__)
```

(Two auxiliary macros are needed to force expansion of `__COUNTER__` before `##` catenation.)

I’m not repeating all the actual registers and bits here; you can find them [in the repository][].

[in the repository]: https://github.com/yurivkhan/teck/blob/9386d80d67322e2d0e415ebff5f086d6b3ed6e1b/mg84fl54bd.h