### Getting Events ###

To read the events from a device, we'll open a file descriptor for the device with the path "/dev/input/eventXX" (the path of the tablet in the input directory). 

### Find Wacom kernel devices (Example Code) ###

>Note: make sure you run all of these kernel code examples as sudo.

The first thing we'll want to do when writing an application that utilizes Wacom devices at the kernel level is to see which devices are available. You'll find the example code to do this in <code>devices.c</code>. <code>devices.c</code> uses EVIOCGNAME to examine the name of each device in <code>/dev/input</code>:
<pre>
                ioctl(fd, EVIOCGNAME(sizeof(name)), name);
</pre>
Then (for our example code purposes) we'll then check if that name starts with "Wacom". We'll use the the path that you find (eg. <code>/dev/input/event5</code>) as a command line argument for the rest of the applications in these kernel code examples. 

Example output:
<pre>

$ gcc -o devices devices.c 
$ sudo ./devices 

/dev/input/event6:    Wacom Intuos Pro M Finger
/dev/input/event6:    Wacom Intuos Pro M Pad
/dev/input/event5:    Wacom Intuos Pro M Pen
</pre>

Notice that one device (here Intuos Pro) can have up to three kernel devices associated with it: one each for the Pen, Pad, and Finger. (The EKR can have up to 5 devices associated with it.) To get events from the physical device you'll have to read events from each kernel device separately.

### Find Supported Events ###
To utilize events from our device, we'll need to know which event codes our device supports.

The example code for this section is <code>supported-event-types.c</code>. 

<pre>
$ gcc -o supported-event-types supported-event-types.c
$ sudo ./supported-event-types /dev/input/event5

</pre>

This program will just display the integer event codes. To find the meaning of these hex constants, see the event code hex constants in [input-event-codes.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h) in the linux kernel source code. 

The example code loops over each type of event. Inside each type we use an inner loop to check to see if our device supports each particular code:

<pre>
                        for (code = 0; code < KEY_MAX; code++) {
                                if (test_bit(code, bit[type])) {
                                        printf("                Event code %d\n", code);
                                        if (type == EV_ABS)
                                                print_absdata(fd, code);
                                }
			}
</pre>

For example the Wacom Intuos Pro supports (among others) events of type 3 and codes 0,1,2:
<pre>
  ...
  Events of type 3
		Event code 0
			Value   6266
			Min        0
			Max    44704
			Fuzz       4
			Resolution     200
		Event code 1
			Value  16062
			Min        0
			Max    27940
			Fuzz       4
			Resolution     200
		Event code 2
			Value      0
			Min     -900
			Max      899
			Resolution     280
     ...
</pre>
These codes are ABS_X, ABS_Y, and ABS_Z respectively. Use the example code to see the rest of the event types your device supports.