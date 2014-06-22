Last time, we got to the Address state, but it’s not yet the end of bus enumeration. At the very least, we need to have a Configuration descriptor and to communicate it to the host when asked.

In the Device descriptor we said we have one Configuration. So the host will next ask us for the descriptor of Configuration 1, by sending us a Device `GET_DESCRIPTOR` request with `wValue` containing the Configuration descriptor type in the high byte and 1 (the configuration index) in the low byte.

In response to this request, we need to transmit the configuration descriptor itself, then each of the Interface descriptors with all of their Endpoint descriptors interleaved. As a HID device, we are also expected to send with each Interface descriptor its HID descriptor, right before the Endpoint descriptors; then the host will ask us for the class-specific Report descriptor.

----

In order to transmit the various descriptors in the expected order, we put them all into a separate `struct`:

```c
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
	// [HID] 7.1
	dtype_HID = 0x21,
	dtype_HID_REPORT = 0x22,
	dtype_HID_PHYSICAL = 0x23
} UsbDescriptorType;

typedef enum UsbDeviceClass
{
	dclass_PER_INTERFACE = 0, // [USB] Table 9-8
	dclass_HID = 3 // [HID] 4.1
} UsbDeviceClass;

typedef enum UsbDeviceSubClass
{
	dsubclass_PER_INTERFACE = 0, // [USB] Table 9-8
	dsubclass_HID_BOOT = 1 // [HID] 4.2
} UsbDeviceSubClass;

typedef enum UsbDeviceProtocol
{
	dproto_PER_INTERFACE = 0, // [USB] Table 9-8
	// [HID] 4.3
	dproto_HID_BOOT_KEYBOARD = 1,
	dproto_HID_BOOT_MOUSE = 2
} UsbDeviceProtocol;

// [USB] Table 9-10
typedef enum UsbConfigurationAttributes
{
	cfa_reserved1 = 0x80,
	cfa_self_powered = 0x40,
	cfa_remote_wakeup = 0x20
} UsbConfigurationAttributes;

// [USB] Table 9-10
typedef struct UsbConfigurationDescriptor
{
	uint8_t bLength;
	UsbDescriptorType bDescriptorType;
	uint16_t wTotalLength;
	uint8_t bNumInterfaces;
	uint8_t bConfigurationValue;
	uint8_t iConfiguration;
	UsbConfigurationAttributes bmAttributes;
	uint8_t bMaxPower;
} UsbConfigurationDescriptor;

// [USB] Table 9-12
typedef struct UsbInterfaceDescriptor
{
	uint8_t bLength;
	UsbDescriptorType bDescriptorType;
	uint8_t bInterfaceNumber;
	uint8_t bAlternateSetting;
	uint8_t bNumEndpoints;
	UsbDeviceClass bInterfaceClass;
	UsbDeviceSubClass bInterfaceSubClass;
	UsbDeviceProtocol bInterfaceProtocol;
	uint8_t iInterface;
} UsbInterfaceDescriptor;

// [USB] Table 9-13
typedef enum UsbEndpointAttributes
{
	epattr_transfer_mask = 0x03,
	epattr_transfer_control = 0x00,
	epattr_transfer_isochronous = 0x01,
	epattr_transfer_bulk = 0x02,
	epattr_transfer_interrupt = 0x03,

	epattr_sync_mask = 0xC0,
	epattr_sync_none = 0x00,
	epattr_sync_asynchronous = 0x40,
	epattr_sync_adaptive = 0x80,
	epattr_sync_synchronous = 0xC0,

	epattr_usage_mask = 0x30,
	epattr_usage_data = 0x00,
	epattr_usage_feedback = 0x10,
	epattr_usage_implicit_feedback = 0x20,
} UsbEndpointAttributes;

// [USB] Table 9-13
typedef struct UsbEndpointDescriptor
{
	uint8_t bLength;
	UsbDescriptorType bDescriptorType;
	uint8_t bEndpointAddress;
	UsbEndpointAttributes bmAttributes;
	uint16_t wMaxPacketSize;
	uint8_t bInterval;
} UsbEndpointDescriptor;

// [HID] 6.2.1
typedef struct HidClassDescriptorHeader
{
	UsbDescriptorType bDescriptorType;
	uint16_t wDescriptorLength;
} HidClassDescriptorHeader;

// [HID] 6.2.1
typedef struct HidDescriptor
{
	uint8_t bLength;
	UsbDescriptorType bDescriptorType;
	bcd bcdHID;
	uint8_t bCountryCode;
	uint8_t bNumDescriptors;
	HidClassDescriptorHeader descriptors[1];
} HidDescriptor;

// [USB] 9.6.3
typedef struct UsbFullConfigurationDescriptor
{
	UsbConfigurationDescriptor configuration_descriptor;
	UsbInterfaceDescriptor interface_descriptor;
	HidDescriptor hid_descriptor;
	UsbEndpointDescriptor endpoint_descriptor;
	// TODO: one more interface and endpoint for media keys
} UsbFullConfigurationDescriptor;

const UsbFullConfigurationDescriptor __code full_configuration_descriptor = {
	.configuration_descriptor = {
		.bLength = sizeof(UsbConfigurationDescriptor),
		.bDescriptorType = dtype_CONFIGURATION,
		.wTotalLength = htous(sizeof(UsbFullConfigurationDescriptor)),
		.bNumInterfaces = 1, // TODO: 2
		.bConfigurationValue = 1,
		.iConfiguration = 0,
		.bmAttributes = cfa_reserved1 | cfa_remote_wakeup,
		.bMaxPower = 50, // 100 mA
	},
	.interface_descriptor = {
		.bLength = sizeof(UsbInterfaceDescriptor),
		.bDescriptorType = dtype_INTERFACE,
		.bInterfaceNumber = 0,
		.bAlternateSetting = 0,
		.bNumEndpoints = 1,
		.bInterfaceClass = dclass_HID,
		.bInterfaceSubClass = dsubclass_HID_BOOT,
		.bInterfaceProtocol = dproto_HID_BOOT_KEYBOARD,
		.iInterface = 0,
	},
	.hid_descriptor = {
		.bLength = sizeof(HidDescriptor),
		.bDescriptorType = dtype_HID,
		.bcdHID = htous(0x111),
		.bCountryCode = 0,
		.bNumDescriptors = 1,
		.descriptors = {
			[0] = {
				.bDescriptorType = dtype_HID_REPORT,
				.wDescriptorLength = htous(sizeof(hid_report_descriptor))
			}
		}
	},
	.endpoint_descriptor = {
		.bLength = sizeof(UsbEndpointDescriptor),
		.bDescriptorType = dtype_ENDPOINT,
		.bEndpointAddress = device_to_host | 1,
		.bmAttributes = epattr_transfer_interrupt,
		.wMaxPacketSize = htous(64),
		.bInterval = 10
	}
};

bool usb_get_device_configuration_descriptor(void) __using(3)
{
	switch (utohs(request.wValue) & 0xFF) // Configuration index
	{
	case 0:
		usb_transmit_descriptor(&full_configuration_descriptor,
			sizeof(full_configuration_descriptor));
		return true;
	}
	return false;
}

bool usb_get_device_hid_descriptor(void) __using(3)
{
	switch (utohs(request.wIndex)) // Interface index
	{
	case 1:
		switch (utohs(request.wValue) & 0xFF) // HID descriptor index
		{
		case 0:
			usb_transmit_descriptor(&full_configuration_descriptor.hid_descriptor,
				sizeof(HidDescriptor));
			return true;
		}
	}
	return false;
}

bool usb_get_device_hid_report_descriptor(void) __using(3)
{
	switch (utohs(request.wIndex)) // Interface index
	{
	case 1:
		switch (utohs(request.wValue) & 0xFF) // Report descriptor index
		{
		case 0:
			usb_transmit_descriptor(&hid_report_descriptor,
				sizeof(hid_report_descriptor));
			return true;
		}
	}
	return false;
}

bool usb_get_device_descriptor(void) __using(3)
{
	switch (utohs(request.wValue) >> 8) // Descriptor type
	{
	case dtype_DEVICE:
		usb_transmit_descriptor(&device_descriptor, sizeof(device_descriptor));
		return true;
	case dtype_CONFIGURATION:
		return usb_get_device_configuration_descriptor();
	case dtype_HID:
		return usb_get_device_hid_descriptor();
	case dtype_HID_REPORT:
		return usb_get_device_hid_report_descriptor();
	}
	return false;
}
```

Notice how, in each of the handlers, we switch on the index of the descriptor we are asked, and, for the class-specific descriptors, also on the index of the interface. For now, we are pretending that we have a single interface, with one additional endpoint, and one report descriptor.

Notice also that the host asks us for our Configuration Index 0, but we give it a structure with member `bConfigurationValue` set to 1. This is because the configuration value 0 is reserved for the Assigned state, while any non-zero configuration values move the device into Configured state.

----

By the way, how do we define the report descriptor?

According to the HID spec, the report descriptor, unlike other descriptors, is not a fixed-structure data record. Rather, it is a byte sequence encoding the structure of reports. The report descriptor is composed of items, with each item having a tag and optionally a value.

The easiest way to define such a structure would be as an array of bytes, with actual byte values and their meaning in comments. The reference implementation in the MG84FL54 SDK goes this way:

```c
code BYTE KB_HID_REPORT[]=                       // 
  { 0x05,0x01,                                   // Usage Page (Generic Desktop Control)
    0x09,0x06,                                   // Usage (Keyboard)
    0xA1,0x01,                                   // Collection (Application)
    […]
```

While technically possible, it is very much like programming in machine code. You don’t really program in it, you program in at least an assembly language, and have it automatically translated to machine code.

What we want here is a domain-specific language, a means for us to specify the items in human-readable form that would be translated into suitable binary form.

The HID spec says an item may be short or long, depending on how much data it carries. It also says there are no long items defined yet, so we are left with short ones. A short item may have no argument, or a 1-, 2- or 4-byte argument, and there are specific formats for each data size.

We can express that by defining four macros:

```c
// [HID] 6.2.2
typedef uint8_t HidReportDescriptor[];
// [HID] 6.2.2.2
#define HID_ITEM0(bTag) (bTag)
#define HID_ITEM1(bTag, bData) ((bTag) | 1), (bData)
#define HID_ITEM2(bTag, wData) ((bTag) | 2), \
		((wData) & 0xFF), ((wData) >> 8)
#define HID_ITEM4(bTag, lData) ((bTag) | 3), \
		((lData) & 0xFF), (((lData) >> 8) & 0xFF), \
		(((lData) >> 16) & 0xFF), ((lData) >> 24)
```

There is a big table of possible tags. Let’s encode them as an enum type.

```c
// [HID] 6.2.2.2
typedef enum HidItemType
{
	item_main = 0x00,
	item_global = 0x04,
	item_local = 0x08
} HidItemType;

typedef enum HidItemTag
{
	// Main, [HID] 6.2.2.4
	item_input = 0x80,
	item_output = 0x90,
	item_feature = 0xB0,
	item_collection = 0xA0,
	item_end_collection = 0xC0,
	// Global, [HID] 6.2.2.7
	item_usage_page = 0x04,
	item_logical_minimum = 0x14,
	item_logical_maximum = 0x24,
	item_physical_minimum = 0x34,
	item_physical_maximum = 0x44,
	item_unit_exponent = 0x54,
	item_unit = 0x64,
	item_report_size = 0x74,
	item_report_id = 0x84,
	item_report_count = 0x94,
	item_push = 0xA4,
	item_pop = 0xB4,
	// Local, [HID] 6.2.2.8
	item_usage = 0x08,
	item_usage_minimum = 0x18,
	item_usage_maximum = 0x28,
	item_designator_index = 0x38,
	item_designator_minimum = 0x48,
	item_designator_maximum = 0x58,
	item_string_index = 0x78,
	item_string_minimum = 0x88,
	item_string_maximum = 0x98,
	item_delimiter = 0xA8,
} HidItemTag;
```

Then, by invoking the macros with appropriate tags and data values, we can encode the whole report descriptor:

```c
// [HID] 6.2.2.5
typedef enum HidItemFieldAttributes
{
	field_data = 0x00, field_constant = 0x01,
	field_array = 0x00, field_variable = 0x02,
	field_absolute = 0x00, field_relative = 0x04,
	field_no_wrap = 0x00, field_wrap = 0x08,
	field_linear = 0x00, field_non_linear = 0x10,
	field_preferred_state = 0x00, field_no_preferred = 0x20,
	field_no_null = 0x00, field_null_state = 0x40,
	field_bit_field = 0x00, field_buffered_bytes = 0x100
} HidItemDataAttributes;

// [HID] 6.2.2.6
typedef enum HidCollection
{
	coll_physical = 0x00,
	coll_application = 0x01,
	coll_logical = 0x02,
	coll_report = 0x03,
	coll_named_array = 0x04,
	coll_usage_switch = 0x05,
	coll_usage_modifier = 0x06
} HidCollection;

// [UT] 3
typedef enum HidUsagePage
{
	up_generic_desktop = 0x01,
	up_keyboard = 0x07,
	up_leds = 0x08,
	up_consumer = 0x0C
} HidUsagePage;

typedef enum HidUsage
{
	// Generic Desktop, [UT] 4
	usage_keyboard = 0x06,

	// Keyboard, [UT] 10
	usage_keyboard_left_control = 0xE0,
	usage_keyboard_right_gui = 0xE7,

	// LEDs, [UT] 11
	usage_num_lock = 0x01,
	usage_kana = 0x05,
} HidUsage;

const HidReportDescriptor __code hid_report_descriptor = {
	HID_ITEM1(item_usage_page, up_generic_desktop),
	HID_ITEM1(item_usage, usage_keyboard),
	HID_ITEM1(item_collection, coll_application),

	HID_ITEM1(item_report_size, 1),
	HID_ITEM1(item_report_count, 8),
	HID_ITEM1(item_usage_page, up_keyboard),
	HID_ITEM1(item_usage_minimum, usage_keyboard_left_control),
	HID_ITEM1(item_usage_maximum, usage_keyboard_right_gui),
	HID_ITEM1(item_logical_minimum, 0),
	HID_ITEM1(item_logical_maximum, 1),
	HID_ITEM1(item_input, field_data | field_variable | field_absolute),

	HID_ITEM1(item_report_count, 1),
	HID_ITEM1(item_report_size, 8),
	HID_ITEM1(item_input, field_constant),

	HID_ITEM1(item_report_count, 5),
	HID_ITEM1(item_report_size, 1),
	HID_ITEM1(item_usage_page, up_leds),
	HID_ITEM1(item_usage_minimum, usage_num_lock),
	HID_ITEM1(item_usage_maximum, usage_kana),
	HID_ITEM1(item_output, field_data | field_variable | field_absolute),

	HID_ITEM1(item_report_count, 1),
	HID_ITEM1(item_report_size, 3),
	HID_ITEM1(item_output, field_constant),

	HID_ITEM1(item_report_count, 6),
	HID_ITEM1(item_report_size, 8),
	HID_ITEM1(item_logical_minimum, 0),
	HID_ITEM1(item_logical_maximum, 255),
	HID_ITEM1(item_usage_page, up_keyboard),
	HID_ITEM1(item_usage_minimum, 0),
	HID_ITEM1(item_usage_maximum, 255),
	HID_ITEM1(item_input, field_data | field_array),

	HID_ITEM0(item_end_collection)
};
```

The above is the reference report descriptor for a HID Boot keyboard, transcribed straight from the HID spec. The Boot keyboard protocol is designed to allow BIOSes to work with USB keyboards without having to parse report descriptors. All that a BIOS is expected to do is tell the device “hey I’m a dumb BIOS, go easy on me” and the device will then send reports according to this reference report descriptor. When a real OS boots up, it will reset the device in normal mode, and the keyboard may then enable all kinds of fancy features that need a different report format, like NKRO (Boot only allows 8+6KRO, with 8 modifiers and up to 6 normal keys) or media keys.

----

[Now][] the Linux system log after connecting our device looks like this:
[Now]: https://github.com/yurivkhan/teck/tree/e8cbd15b08cdb633b4f83dfca089b229b4789243

```
[578959.616087] usb 2-3.1: new full-speed USB device number 15 using ehci-pci
[578959.726088] usb 2-3.1: New USB device found, idVendor=0e6a, idProduct=030d
[578959.726093] usb 2-3.1: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[578959.726783] usb 2-3.1: can't set config #1, error -32
```

That is, it knows our vendor and product IDs, it got our Manufacturer, Product, and Serial Number strings (which we do not set yet), and it decided to choose configuration 1 (our only, as we told it), but was unable because we don’t handle the SET_CONFIGURATION request.

This and other requests valid in the Address state will be the focus of the next post.