Being able to blink LEDs and measure time is nice and all, but we won’t get very far that way. Of course, three LEDs are enough to display three bits of information; by blinking them, we can transmit an unlimited amount of data. But they won’t be human-readable. Even reading an 8-bit key index would be hard if it were encoded as 8 flashes.

So we want to be a proper USB device implementing the Human Interface Device protocol.

The controller board does most of the necessary things for us. We “only” have to implement the request handling logic.

To talk to the hardware USB implementation, the firmware needs to access USB Special Function Registers, which are mapped at addresses 0xFF00 to 0xFFFF. The SDCC syntax for that is:

```c
volatile unsigned char __xdata __at(0xFFC0) DCON;
```

We also want to define bit mask constants for each register:

```c
/* DCON bits */
#define SRWKP 0x10
#define EP3DIR 0x08
```

But, typing out all that for all Megawin’s USB registers is a bit too tedious, so we will take a shortcut with a bit of preprocessor magic and a GCC-specific extension `__COUNTER__` macro.

```c
#ifndef USB_H_INCLUDED
#define USB_H_INCLUDED

#define USB_CATENATE(a,b) a ## b
#define USB_UNUSED(n) USB_CATENATE(USB_UNUSED_, n)
#define _ USB_UNUSED(__COUNTER__)

#define USB_SFR(address, name) \
	volatile unsigned char __xdata __at(address) name
#define USB_SFR_(address, name, bit7, bit6, bit5, bit4, bit3, bit2, bit1, bit0) \
	USB_SFR(address, name); \
	enum { bit7 = 0x80, bit6 = 0x40, bit5 = 0x20, bit4 = 0x10, \
		bit3 = 0x08, bit2 = 0x04, bit1 = 0x02, bit0 = 0x01 }

USB_SFR_(0xFFC0, DCON,   _,     _,       _,     SRWKP,  EP3DIR, _,      _,      _);
USB_SFR (0xFFD8, UADDR);
USB_SFR_(0xFFC9, UPCON,  CONEN, _,       URWU,  _,      _,      URST,   URSM,   USUS);
USB_SFR_(0xFFD9, IEN,    _,     _,       _,     _,      _,      EFSR,   EF,     _);
USB_SFR_(0xFFDA, UIE,    SOFIE, ASOFIE,  _,     UTXIE2, _,      UTXIE1, URXIE0, UTXIE0);
USB_SFR_(0xFFDB, UIFLG,  SOFIF, ASOFIF,  _,     UTXD2,  _,      UTXD1,  URXD0,  UTXD0);
USB_SFR_(0xFFDC, UIE1,   _,     _,       _,     _,      _,      _,      URXIE3, UTXIE3);
USB_SFR_(0xFFDD, UIFLG1, _,     _,       _,     _,      _,      _,      URXD3,  UTXD3);
USB_SFR (0xFFF1, EPINDEX);
USB_SFR_(0xFFE1, EPCON,  RXSTL, TXSTL,   RXDBM, TXDBM,  RXISO,  RXEPEN, TXISO,  TXEPEN);
USB_SFR_(0xFFE2, RXSTAT, RXSEQ, RXSETUP, STOVW, EDOVW,  RXSOVW, ISOOVW, _,      _);
USB_SFR (0xFFE3, RXDAT);
USB_SFR_(0xFFE4, RXCON,  RXCLR, _,       _,     RXFFRC, _,      _,      _,      _);
USB_SFR (0xFFE6, RXCNT);
USB_SFR_(0xFFF2, TXSTAT, TXSEQ, _,       _,     _,      TXSOVW, _,      _,      _);
USB_SFR (0xFFF3, TXDAT);
USB_SFR_(0xFFF4, TXCON,  TXCLR, _,       _,     TXFFRC, _,      _,      _,      _);
USB_SFR (0xFFF6, TXCNT);
USB_SFR_(0xFFC2, SIOCTL, DPI,   DMI,     _,     _,      _,      _,      _,      _);

#undef _

#endif /* USB_H_INCLUDED */
```

The `_` macro expands to `USB_UNUSED_0` the first time it is used, then to `USB_UNUSED_` with successive numbered suffixes.

\[To be continued…]