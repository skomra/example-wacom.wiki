## Overview / Background ##

#### Devices ####

Wacom tablets generally create one or more of the following three types of kernel devices: Pen devices, Touch Devices and Pad Devices.

#### Events ####

You get values from an input device in the form of events. In the Linux kernel source you can find that an input event has the struct format:

<pre>
struct input_event {
	struct timeval time;
	__u16 type;
	__u16 code;
	__s32 value;
};
</pre>

So in Linux, tablet events are interpreted by the kernel and those events are emitted as <code>input_event</code>s. 

Beyond their timestamp, events have three components: types, codes and values. The constants which label the values in an input_event are found in the kernel source tree at <code>include/uapi/linux/input-event-codes.h</code>  (<code>include/uapi/linux/input.h </code> in older kernels).

#### Types ####
Types are broad categories. Here is an annotated list of types from input-event-codes.h:

<pre>
#define EV_SYN			0x00 (Sync Events denote event boundaries)
#define EV_KEY			0x01 (Key Events)
#define EV_REL			0x02 (Relative events)
#define EV_ABS			0x03 (Absolute events)
#define EV_MSC			0x04 (Miscellaneous events)
#define EV_SW			0x05 (Switch events)
#define EV_LED			0x11 
#define EV_SND			0x12
#define EV_REP			0x14
#define EV_FF			0x15
#define EV_PWR			0x16
#define EV_FF_STATUS		0x17
#define EV_MAX	0x1f
</pre>

For Wacom tablet devices, <code>EV_KEY</code> events give you information about which type of tool is being used on the tablet (Pen, Eraser, Airbrush etc.). Information about the position of the device is given using <code>EV_ABS</code> events. Some of these include x/y coordanates, and pressure.

#### Codes ####

Codes let you know how to interpret the values you get from the kernel. If you have a Wacom tablet, a quick way to familiarize yourself with tablet event codes is to use the utility evtest with a Wacom device attached. (evtest is available in most Linux distributions). Here is an example list of codes for one tablet:

<pre>
  Event type 0 (EV_SYN)
  Event type 1 (EV_KEY)
    Event code 272 (BTN_LEFT)
    Event code 273 (BTN_RIGHT)
    Event code 274 (BTN_MIDDLE)
    Event code 275 (BTN_SIDE)
    Event code 276 (BTN_EXTRA)
    Event code 320 (BTN_TOOL_PEN)
    Event code 321 (BTN_TOOL_RUBBER)
    Event code 322 (BTN_TOOL_BRUSH)
    Event code 323 (BTN_TOOL_PENCIL)
    Event code 324 (BTN_TOOL_AIRBRUSH)
    Event code 326 (BTN_TOOL_MOUSE)
    Event code 327 (BTN_TOOL_LENS)
    Event code 330 (BTN_TOUCH)
    Event code 331 (BTN_STYLUS)
    Event code 332 (BTN_STYLUS2)
  Event type 2 (EV_REL)
    Event code 8 (REL_WHEEL)
  Event type 3 (EV_ABS)
    Event code 0 (ABS_X)
    Event code 1 (ABS_Y)
    Event code 2 (ABS_Z)
    Event code 5 (ABS_RZ)
    Event code 6 (ABS_THROTTLE)
    Event code 8 (ABS_WHEEL)
    Event code 24 (ABS_PRESSURE)
    Event code 25 (ABS_DISTANCE)
    Event code 26 (ABS_TILT_X)
    Event code 27 (ABS_TILT_Y)
    Event code 40 (ABS_MISC)
  Event type 4 (EV_MSC)
    Event code 0 (MSC_SERIAL)
</pre>

Note that the codes supported will differ from device to device.

#### Values ####

Values have a Minimum and a Maximum which can be read from the kernel. Here's the example values for device at code (<code>ABS_X</code>). 

<pre>
  Event type 3 (EV_ABS)
    Event code 0 (ABS_X)
      Value      0
      Min        0
      Max    44704
      Fuzz       4
      Resolution     200
</pre>