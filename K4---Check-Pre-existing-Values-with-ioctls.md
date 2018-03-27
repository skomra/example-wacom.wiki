Sections K1, K2, and K3 demonstrate the core concepts of how you would read tablet events. Sections K4 and K5 are more for corner cases or people building a compositor.

### Check Pre-existing Values with ioctls ###

In the first program, we read the value of events as they came to our program from <code>/dev/input</code>. In certain circumstances we'll want to check values from the tablet that existed before we started our application. To do this we'll need to use an ioctl. To be specific, we'll make use of the EVIOCGBIT macro inside an ioctl call. Then we'll check the relevant event codes. Specifically we're looking for the value of input_absinfo.value for the axes we are interested in.

<pre>
for (i = 0; i < ABS_MAX; i++) {
	ioctl(fd, EVIOCGABS(i), &abs_feat)
	printf("existing axis %i value: %d\n", i, abs_feat.value);
}
</pre>

Again the event codes are in [input-event-codes.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h). The example code is in ioctl.c.  Test out this ioctl code by having the pen in contact with the tablet before you run the application.

<pre>
$ gcc -o ioctl ioctl.c
(place pen in contact with tablet)
$ sudo ./ioctl /dev/input/event5

command output:
Current axes values:
X Axis - 10736 (min:0 max:44704 flat:0 fuzz:4)
Y Axis - 12057 (min:0 max:27940 flat:0 fuzz:4)
....
</pre>