Now that we are confident that (1) the compiler works, (2) it produces code for our processor, (3) the resulting binary does not contain any unwanted code; we’d like to build something that will run on the actual hardware. But first we want to make sure we can go back to a working firmware, or to flash a different program.

The stock firmware does this by handling a special USB request, upon receiving which it reboots in ISP mode. But our experimental programs will not have USB handling until much later.

So we will establish a rule: In any unfamiliar situation, reboot to ISP.

And, in the beginning, every situation is unfamiliar.

So let’s write a function to reboot to ISP, and call it immediately upon entering `main`.

### test.c

```c
__sfr __at(0xE7) ISPCR;
#define ISPEN 0x80
#define SWBS  0x40
#define SWRST 0x20
#define CFAIL 0x10
#define MISPF 0x08
#define MS1   0x02
#define MS0   0x01

void _Noreturn reboot_to_isp(void)
{
	ISPCR = SWBS | SWRST | MISPF;
}

int main(void)
{
	reboot_to_isp();
}
```

### test.listing

```
CSEG AT 0000h
  0000 020006       LJMP __sdcc_gsinit_startup

__sdcc_program_startup:
  0003 020020       LJMP _main

__sdcc_gsinit_startup:
  0006 758107       MOV SP, #7h
  0009 120023       LCALL __sdcc_external_startup
  000C E582         MOV A, DPL
  000E 6003         JZ __mcs51_genRAMCLEAR
  0010 020003       LJMP __sdcc_program_startup

__mcs51_genRAMCLEAR:
  0013 E4           CLR A
  0014 78FF         MOV R0, #0FFh
L0007:
  0016 F6           MOV @R0, A
  0017 D8FD         DJNZ R0, L0007
  0019 020003       LJMP __sdcc_program_startup

_reboot_to_isp:
  001C 75E768       MOV 0E7h, #68h
  001F 22           RET

_main:
  0020 02001C       LJMP _reboot_to_isp

__sdcc_external_startup:
  0023 758200       MOV DPL, #0h
  0026 22           RET

END
```

Now, if everything works as it should, then after flashing this program, the device will reboot back to the ISP DFU code, ready for another reflash.

Testing shows it is indeed the case. So we are ready for further experimentation.