### Check the the tablet mode (LED) ###

Recent Intuos Professional tablets have a mode switch. The mode switch state is shown to the user on the hardware with LEDs. To distinguish the mode switch from other LEDs that might be on the tablet, it is best to call these LEDs the mode switch.

To find the current state of the mode switch, we'll need to read from sysfs. Sysfs is a kernel file system where you get information about (among other things) hardware devices.

To do this we'll "simply" search the wacom directory in sysfs. Starting with the <code>/sys/bus/hid/drivers/wacom</code> directory, we'll look for Wacom devices. Actual devices start with the character '0' so we'll examine any entries in the wacom directory that start with the that character. If they do start with zero, we'll see if they have a subdirectory "<code>wacom_led</code>", and in turn read the value of the sysfs file "<code>status_led0_select</code>" file from that subdirectory. Note: Some display tablets have a second file "<code>status_led1_select</code>" which you would also want to read the value of.

> Note: you don't need to be root (sudo) to read from the <code>/sys/bus/hid/drivers/wacom</code> directory

example output:
<pre>
$ gcc -o find-leds find-leds.c
$ ./find-leds 

/sys/bus/hid/drivers/wacom/0003:056A:0315.0003/wacom_led/status_led0_select - value of mode switch=0
/sys/bus/hid/drivers/wacom/0003:056A:0315.0004 - no devices with leds
</pre>