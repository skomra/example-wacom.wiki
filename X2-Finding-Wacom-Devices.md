### Finding Wacom Devices ###

The example code for this section is <code>xinput-list-wacom-devices.c</code>. 

Compile and run it as such:
<pre>
$ gcc -o xinput-list-wacom-devices xinput-list-wacom-devices.c -lX11 -lXi
$ ./xinput-list-wacom-devices
</pre>

To work with X events from a Wacom tablet you'll need to first see which tablet devices are available. To do this we'll just use <code>XIQueryDevice()</code> with the <code>XIAllDevices</code> const value. 

<pre>
        devices = XIQueryDevice(display, XIAllDevices, &ndevices);

        for (i = 0; i < ndevices; i++) {
                device = devices[i];

                if (strncmp("Wacom", device.name, 5) != 0)
                        continue;

                printf("id: %d - %s \n", device.deviceid, device.name);
        }

</pre>

Then, for our purposes here, we'll just check to see if the <code>device.name</code> begins with Wacom.

<pre>
$ gcc -o xinput-list-wacom-devices xinput-list-wacom-devices.c -lX11 -lXi
$ ./xinput-list-wacom-devices 
id: 16 - Wacom Intuos Pro M Pen stylus 
id: 17 - Wacom Intuos Pro M Pen eraser 
id: 18 - Wacom Intuos Pro M Pen cursor 
id: 19 - Wacom Intuos Pro M Pad pad 
id: 20 - Wacom Intuos Pro M Finger touch
</pre>

As you can see <code>XIQueryDevice</code> lets us know what Wacom devices we have available. In this case the Intuos Pro has a stylus, eraser, cursor, pad and touch.
