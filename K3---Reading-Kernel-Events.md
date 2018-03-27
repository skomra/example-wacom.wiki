### Reading Kernel Events ###

Now we know which event types and codes our device supports. Next we'll read these events as they stream from the kernel.

To read events from the kernel we can read their file descriptor which is available at <code>/dev/input/eventX</code>, where X is replaced by an integer you found with the "devices" program from the first example program ("Find Wacom kernel devices" above). Again, use this path as a command line argument to the "pressure" executable.

Compile and run pressure.c like this:
<pre>
$gcc -o pressure pressure.c
$sudo ./pressure /dev/input/eventX
</pre>

Here we'll read events in a loop and (for the event types that we select) we'll print each axis event to the console.

<pre>
fd = open(argv[1], O_RDONLY)
while (1) {
	sz = read(fd, events, sizeof(struct input_event) * 128);

	for (i = 0; i < (int) (sz / sizeof(struct input_event)); i++) {

                        printf("%ld.%06ld type %d code %d value %d\n",
                                events[i].time.tv_sec,
                                events[i].time.tv_usec,
                                events[i].type,
                                events[i].code,
                                events[i].value);
                }
}
</pre>

Compile and run pressure.c like this:
<pre>
gcc -o pressure pressure.c
sudo ./event-log /dev/input/eventX
</pre>

The pressure.c program displays the values of X, Y, and Pressure in separate columns. You can find the values of other event codes (tilt etc.) by adding checks for them in the event loop. Their event codes are found in [input-event-codes.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h).

<pre>
Example output:
...
			y value 14803
						pressure value 1958
x value 13585
			y value 14806
						pressure value 1846
x value 13588
...
</pre>

## Special Cases ##
The preceding code examples demonstrate the core concepts of how you would read tablet events. The next two examples (K4, K5) are more for corner cases or people building a compositor.