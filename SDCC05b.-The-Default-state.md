A USB device can be in one of five states:

* _Attached_ to an inactive hub;
* _Powered_ which is where we start out;
* _Default_ where we get right after a reset;
* _Address_ assigned; and
* _Configured_ where all the real work gets done.

Also, the latter three may also be Suspended. This is a state when we have to power down as much as we can.

We do not have to worry about Attached because unless we have power we aren’t even running.

Then the user plugs us in, we are Attached and Powered, start up, connect to USB and get reset to the Default state.

The Default state is a brief intermediate step in the bus enumeration process before we are given a USB address. Only one device on a single USB bus can be in the Default state at the same time because at this point the only way the host can address us is by “hey you”, and if there were two then all kinds of chaos would ensue.

In the Default state, five distinct things can happen that we need to be able to handle:

* We might lose power and/or connection to USB. This is not very interesting and the next time we are plugged in we start afresh from Powered through reset to Default.
* We might get another reset, for whatever reason. This gets us again to the same Default state.
* We might be Suspended and then either Resumed back to Default or force a remote wakeup.
* The host might ask for our descriptors (“Hey you, what’s your name?”).
* Or it might assign us an address (“Hey you, from now on I’ll call you Number Three”).

We will track and visualize the states by lighting different combinations of LEDs while progressing through each state:

```c
typedef enum UsbState {
	state_powered,
	state_default,
	state_address,
	state_configured
} UsbState;
UsbState usb_state = state_powered;

void set_state(UsbState new_state) __using(3)
{
	usb_state = new_state;
	P3_5 = !(new_state & 1);
	P3_6 = !(new_state & 2);
}

void init_usb(void)
{
	set_state(state_powered);
	[…]
}
```

----

Last time, we left one bit hanging. We said we don’t know what to do on reset. Now we know what to expect, so we can think about it.

* We need to be able to receive Reset, Suspend and Resume events. The `EFSR` bit in `IEN` gives us that but we will need to implement reaction to the `USUS` flag.
* We also need to receive USB requests. These come as data received via endpoint 0, so we need to enable `EF` in `IEN` and `URXIE0` in `UIE`; when data comes in, we get a USB interrupt with the `URXD0` flag set.
* We will also have to transmit data in response to the requests. The MG84FL54 has a limited FIFO buffer through which we can transmit, so we need to know when the transmission is complete and write more data into the FIFO. This is controlled by the `UTXIE0` flag in `UIE`; we will receive a USB interrupt with `UTXD0` set.

So our new reaction to the USB reset is:

```c
void usb_reset(void) __using(3)
{
	// Enable transmit and receive for endpoint 0
	EPINDEX = 0;
	EPCON = RXEPEN | TXEPEN;
	TXCON = TXCLR;
	RXCON = RXCLR;

	// Enable USB interrupts for reset/suspend/resume and endpoint 0 transmit/receive
	IEN = EFSR | EF;
	UIE = URXIE0 | UTXIE0;

	[…]
	set_state(state_default);
}

void usb_isr(void) __interrupt(15) __using(3)
{
	unsigned char upcon;
	[…]
	upcon = UPCON;
	if (upcon & URST)
	{
		UPCON = (upcon & ~(URST|URSM|USUS)) | URST;
		usb_reset();
		return;
	}
	[…]
```

----

When the host sends us anything, we will receive a USB interrupt with the flag `URXD0`. I’m assuming that the MG84FL54’s FIFO is able to buffer up to 64 bytes of data (which can accommodate the USB request setup token just fine) and give us a USB interrupt with the `RXSETUP` flag set in the Endpoint 0’s `RXSTAT` register.

Now we need to read it out of the FIFO. To read the received data, we clear `EDOVW` in `RXSTAT` and then repeatedly read the `RXDAT` register.

We then acknowledge the receipt of the Setup token, handle the request, and tell the USB subsystem that we’re done with this transfer. If request handling fails, we stall the endpoint 0:

```c
void usb_receive(uint8_t __near * buffer, uint8_t size) __using(3)
{
	if (size < RXCNT) size = RXCNT;
	while (size --> 0)
	{
		*buffer++ = RXDAT;
	}
}

void usb_isr(void) __interrupt(15) __using(3)
{
	[…]
	unsigned char uiflg;
	[…]
	uiflg = UIFLG;
	if (uiflg & URXD0) // Received some bytes
	{
		UIFLG = URXD0; // Acknowledge them
		EPINDEX = 0;
		if (RXSTAT & RXSETUP) // Got a complete Setup token
		{
			RXSTAT &= ~EDOVW;
			usb_receive((unsigned char __near *)&request, sizeof(request));
			RXSTAT &= ~RXSETUP;
			if (!usb_request())
			{
				EPCON |= TXSTL | RXSTL;
			}
			RXCON |= RXFFRC;
		}
	}
	[…]
}
```

What’s with that `request` variable, how do we define that? The structure is described in the USB 2.0 spec, Table 9-2. It’s quite simple.

```c
#include <stdint.h>

// Data types and constants from:
// [USB] Table 9-2
typedef enum UsbRequestType {
	host_to_device = 0x00,
	device_to_host = 0x80,

	rtype_mask = 0x60,
	rtype_standard = 0x00,
	rtype_class = 0x20,
	rtype_vendor = 0x40,

	recipient_mask = 0x1F,
	recipient_device = 0x00,
	recipient_interface = 0x01,
	recipient_endpoint = 0x02,
	recipient_other = 0x03
} UsbRequestType;

// [USB] Table 9-4
typedef enum UsbRequest
{
	request_GET_STATUS = 0,
	request_CLEAR_FEATURE = 1,
	request_SET_FEATURE = 3,
	request_SET_ADDRESS = 5,
	request_GET_DESCRIPTOR = 6,
	request_SET_DESCRIPTOR = 7,
	request_GET_CONFIGURATION = 8,
	request_SET_CONFIGURATION = 9,
	request_GET_INTERFACE = 10,
	request_SET_INTERFACE = 11,
	request_SYNCH_FRAME = 12
} UsbRequest;

// [USB] Table 9-2
typedef struct UsbRequestSetup
{
	UsbRequestType bmRequestType;
	UsbRequest bRequest;
	uint16_t wValue;
	uint16_t wIndex;
	uint16_t wLength;
} UsbRequestSetup;

UsbRequestSetup request;
```

We are assuming here that the compiler will treat this structure as packed, and that the enums will be byte-sized. But that’s a sensible assumption for an 8-bit controller and enum values less than 256.

You could stop now and ask if we really had to type out that request structure and the enums. Surely there are already several places where USB requests are already implemented, could we just grab a header from them?

* The Linux kernel has a `<linux/usb/ch9.h>` header, named after the USB specification chapter 9. It is licensed under GPLv2 _only_, and that would be an unfortunate limitation for us as we want GPLv3.
* The `libusb` library has `<libusb.h>`, and it is licensed under LGPLv2.1 or later. But that file includes several others and declares libusb’s functions as well. A bit too heavy for us.
* There is, theoretically, also the Windows DDK. I don’t even want to consider making it a compile dependency for the firmware.

So, let’s for now just define all we need ourselves.

The `usb_request` function will ultimately need to dispatch on the `bmRequestType` and `bRequest` fields and handle the request. We do each level of dispatch in a separate function. First, see if the request is directed at the Device, one of its Interfaces, or any of their Endpoints:

```c
bool usb_request(void) __using(3)
{
	switch (request.bmRequestType & recipient_mask)
	{
	case recipient_device:
		return usb_device_request();
	}
	return false;
}
```

In the Default state, we only handle Device requests; will add more recipients later.

Then, whether it is a Standard request or Class-specific. (Also Vendor-specific when we get to that.)

```c
bool usb_device_request(void) __using(3)
{
	switch (request.bmRequestType & rtype_mask)
	{
	case rtype_standard:
		return usb_standard_device_request();
	}
	return false;
}
```

Again, we only handle a couple of Standard requests. These are `GET_DESCRIPTOR` and `SET_ADDRESS`.

The latter has one quirk. In response to it, we must take the address assigned to us and assign it to the `UADDR` register. But we must not do that until after the whole control transfer is over. So we just stash the new address into a variable, to be dealt with later, and send a zero-length status response.

```c
bool usb_standard_device_request(void) __using(3)
{
	switch (request.bRequest)
	{
	case request_GET_DESCRIPTOR:
		return usb_get_device_descriptor();
	case request_SET_ADDRESS:
		new_address = request.wValue;
		usb_transmit_dynamic(0);
		return true;
	}
	return false;
}
```

For `GET_DESCRIPTOR`, we just continue the pattern of dispatching.

```c
bool usb_get_device_descriptor(void) __using(3)
{
	switch (utohs(request.wValue) >> 8) // Descriptor type
	{
	case dtype_DEVICE:
		return usb_transmit_descriptor(&device_descriptor, sizeof(device_descriptor));
	}
	return false;
}
```

What’s that `utohs` function? Well, the USB specification dictates that all multibyte values are sent in little-endian order. Our compiler, SDCC, happens to use little-endian order as well, but not all 8051 compilers are like that. The one that compiled the original TECK firmware, for example, was a big-endian one. Better be explicit and define a couple of macros to convert USB to native order and vice-versa. (They are named after `htons` and `ntohs`, Host to Network / Network to Host, but using `u` for USB in place of `n` for Network.)

```c
// USB to host byte order
#define utohs(x) (x) // Both USB and SDCC use little-endian order
// Host to USB byte order
#define htous(x) (x)
```

The `usb_transmit_descriptor` function receives a block of data and its size and arranges for it to be transmitted to the host. It also checks how much of the descriptor the host asked for, because it’s common for the host to first ask only 8 bytes of the device descriptor.

```c
void usb_transmit_descriptor(const void* buffer, uint8_t size) __using(3)
{
	if (size > utohs(request.wLength))
		size = utohs(request.wLength);
	EPINDEX = 0;
	usb_transmit(buffer, size);
}
```

Actual transmission might have to be done in several chunks if any of our transfers exceed 64 bytes. So let’s set up two global variables that track where we are transferring from and how much is remaining.

```c
const uint8_t* usb_transmit_ptr;
uint8_t usb_transmit_size;

void usb_transmit(const uint8_t* buffer, uint8_t size) __using(3)
{
	usb_transmit_ptr = buffer;
	usb_transmit_size = size;
	usb_transmit_chunk();
}
```

Each time the transmit FIFO is ready, we send as much as we can, but not more than the maximum size of 64 bytes, and update the globals. If the chunk is incomplete, we’re done. (From this it follows that if the data is evenly divisible by the max chunk size, there will be one zero-sized chunk at the end.)

```c
enum { MAX_DATA_PACKET_SIZE = 64 };

void usb_transmit_chunk(void) __using(3)
{
	uint8_t chunk_size = usb_transmit_size, remaining;
	if (chunk_size > MAX_DATA_PACKET_SIZE)
		chunk_size = MAX_DATA_PACKET_SIZE;

	for (remaining = chunk_size; remaining --> 0 ;)
	{
		TXDAT = *usb_transmit_ptr++;
	}
	TXCNT = chunk_size;
	usb_transmit_size -= chunk_size;
	if (chunk_size < MAX_DATA_PACKET_SIZE)
	{
		usb_transmit_ptr = 0;
	}
}
```

When each chunk is transmitted, we get a USB interrupt with `UTXD0` set. That’s a signal for us to send the next one (if any).

```c
void usb_isr(void) __interrupt(15) __using(3)
{
	[…]
	if (uiflg & UTXD0)
	{
		UIFLG = UTXD0;
		EPINDEX = 0;
		if (!usb_transmit_ptr)
			usb_transmit_done();
		else
			usb_transmit_chunk();
		return;
	}
}
```

We call the `usb_transmit_done` function when all chunks are sent. That function is in fact a good place to finish the handling of `SET_ADDRESS`:

```c
void usb_transmit_done(void) __using(3)
{
	if (new_address)
	{
		UADDR = new_address;
		new_address = 0;
		set_state(state_address);
	}
}
```

The `usb_transmit_dynamic` function I used in `SET_ADDRESS` handling will be used when we only have a few bytes to transmit and they are not constant. It needs to set up the globals so that the interrupt handler will do the right thing:

```c
void usb_transmit_dynamic(uint8_t size) __using(3)
{
	usb_transmit_ptr = 0;
	usb_transmit_size = 0;
	TXCNT = size;
}
```

What’s left is the `device_descriptor` constant. For now, let’s use this. We’ll flesh it out some time later.

```c
typedef uint8_t string_id;
typedef uint16_t bcd;

// [USB] Table 9-5
typedef enum UsbDescriptorType
{
	dtype_DEVICE = 1,
	dtype_CONFIGURATION = 2,
	dtype_STRING = 3,
	dtype_INTERFACE = 4,
	dtype_ENDPOINT = 5,
	dtype_DEVICE_QUALIFIER = 6,
	dtype_OTHER_SPEED_CONFIGURATION = 7,
	dtype_INTERFACE_POWER = 8,
} UsbDescriptorType;

typedef enum UsbDeviceClass
{
	dclass_PER_INTERFACE = 0, // [USB] Table 9-8
} UsbDeviceClass;

typedef enum UsbDeviceSubClass
{
	dsubclass_PER_INTERFACE = 0, // [USB] Table 9-8
} UsbDeviceSubClass;

typedef enum UsbDeviceProtocol
{
	dproto_PER_INTERFACE = 0, // [USB] Table 9-8
} UsbDeviceProtocol;

// [USB] Table 9-8
typedef struct UsbDeviceDescriptor
{
	uint8_t bLength;
	UsbDescriptorType bDescriptorType;
	bcd bcdUSB;
	UsbDeviceClass bDeviceClass;
	UsbDeviceSubClass bDeviceSubClass;
	UsbDeviceProtocol bDeviceProtocol;
	uint8_t bMaxPacketSize0;
	uint16_t idVendor;
	uint16_t idProduct;
	bcd bcdDevice;
	string_id iManufacturer;
	string_id iProduct;
	string_id iSerialNumber;
	uint8_t bNumConfigurations;
} UsbDeviceDescriptor;

enum
{
	VID_MEGAWIN = htous(0x0E6A),
	PID_TECK = htous(0x030D), // TODO: change this to 030C
	DEVICE_VERSION = htous(0x350) // TODO: change to 0400
};

const UsbDeviceDescriptor __code device_descriptor = {
	.bLength = sizeof(UsbDeviceDescriptor),
	.bDescriptorType = dtype_DEVICE,
	.bcdUSB = htous(0x0200),
	.bDeviceClass = dclass_PER_INTERFACE,
	.bDeviceSubClass = dsubclass_PER_INTERFACE,
	.bDeviceProtocol = dproto_PER_INTERFACE,
	.bMaxPacketSize0 = 64,
	.idVendor = VID_MEGAWIN,
	.idProduct = PID_TECK,
	.bcdDevice = DEVICE_VERSION,
	.iManufacturer = 0, // TODO:
	.iProduct = 0, // TODO:
	.iSerialNumber = 0,
	.bNumConfigurations = 1
};
```

(I’m using a different Product ID so as not to interfere with my main keyboard, which is, of course, another Truly Ergonomic. 030C is the Product ID in production mode; when in ISP DFU mode, the device identifies itself as 030B.)

----

This was a long post, and we’re only halfway to the Configured state. Next is going to be even longer ;)

If you are following along, see the full code in commit [dd042de][]. When uploaded into the device, it first lights the rightmost LED (indicating it entered the Default state), then turns it off and lights the leftmost one as it gets Assigned an address. The middle LED keeps blinking to indicate that the main program runs.
[dd042de]: https://github.com/yurivkhan/teck/tree/dd042de59b366554d4c828551c72a0cc537f4a35

At the same time, the Linux system log spews these lines:

```
[438433.592151] usb 2-3.1: new full-speed USB device number 88 using ehci-pci
[438443.700282] usb 2-3.1: unable to read config index 0 descriptor/start: -110
[438443.700288] usb 2-3.1: can't read configurations, error -110
[438443.792186] usb 2-3.1: new full-speed USB device number 89 using ehci-pci
[438453.900287] usb 2-3.1: unable to read config index 0 descriptor/start: -110
[438453.900293] usb 2-3.1: can't read configurations, error -110
[438453.992164] usb 2-3.1: new full-speed USB device number 90 using ehci-pci
[438464.012290] usb 2-3.1: unable to read config index 0 descriptor/start: -110
[438464.012295] usb 2-3.1: can't read configurations, error -110
[438464.104165] usb 2-3.1: new full-speed USB device number 91 using ehci-pci
[438474.124296] usb 2-3.1: unable to read config index 0 descriptor/start: -110
[438474.124301] usb 2-3.1: can't read configurations, error -110
[438474.128170] hub 2-3:1.0: unable to enumerate USB device on port 1
```

The kernel is telling us it can’t read the device’s configuration descriptors. That’s expected, as we don’t yet have any. But having at least one configuration is a requirement for being Configured, and being configured is the main point of any USB device. So that will be our next focus.