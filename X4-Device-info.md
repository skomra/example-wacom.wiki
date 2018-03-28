This section continues to use the example code from the previous section: <code>find-pressure.c</code>.

### Device info ###

To know what these valuators represent we'll need to take a step back and look at how we get the information about a device.

Once we've selected a device to monitor we'll check the labels for its valuators. To do this we'll check the label of each XIValuatorClass in a loop.  For most common devices you should see Absolute X, Absolute Y, Absolute Pressure, Absolute Tilt X, Absolute Tilt Y, and Absolute Wheel (The Wheel valuator is only used by certain styli.)

Finally we'll read the values of the valuators as the device is moved around on the tablet. To read a tablet event, we'll need to get the XEvent cookie. 

<pre>
XGenericEventCookie *cookie = &ev.xcookie;
</pre>

Once we have the cookie we'll parse and display the valuators that are in the cookie's <code>XIRawEvent</code> data:

<pre>
    for (i = 0; i < event->valuators.mask_len * 8; i++) {
        if (XIMaskIsSet(event->valuators.mask, i)) {
            printf(" raw valuator %d: %f\n", i, *valuator);
            valuator++;
        }
    }
</pre>