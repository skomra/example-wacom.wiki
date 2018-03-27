### Getting X Events ###

Our next demo application we will focus on getting events from the Pen stylus device (id 16 above). As an example method of getting device events, this approach can easily be extended to the other device types.  

To work with the X Server we'll need to first get the display and then create an X window with XCreateSimpleWindow.

<pre>
	dpy = XOpenDisplay(NULL);
        Window win = XCreateSimpleWindow(dpy, DefaultRootWindow(dpy), 0, 0, 1200,
                800, 0, 0, WhitePixel(dpy, 0));
</pre>

> old: To get the X events for this Wacom Pen device we'll find a device that ends with the word "stylus" (similar to the string matching used above). Once we have located the stylus device we will set the deviceid on our XIEventMask with it.

Next, to get events well want to select a device to get the events from. To find a Wacom device we'll iterate over the X server's list of devices until we find a device that ends with the substring "stylus". 

Note there are other (better) ways to find the stylus and this method will only find the last stylus. You'll want to do more sophisticated device selection in your application.

To get the list of devices we'll call XIQuerryDeivce with the display, the constant XIAllDevices, and an int which will serve as a return value for the number of devices.

Our event mask requests XI_RawMotion events so we'll also set that part of the mask here as well:

<pre>
        stylus  = find_stylus(dpy, XIAllDevices);
        if (stylus)
                mask.deviceid = stylus;
...
        XISetMask(mask.mask, XI_RawMotion);

        XISelectEvents(dpy, DefaultRootWindow(dpy), &mask, 1);
</pre>

After that we send the mask to <code>XISelectEvents()</code> and register for events on the <code>DefaultRootWindow</code>.

Now that we've requested the events we just need to process them once they are sent to us. We'll read the events in a loop.

<pre>
    while(1) {
        XGenericEventCookie *cookie = &ev.xcookie;

        XNextEvent(dpy, &ev);
        if (cookie->type != GenericEvent ||
            cookie->extension != xi_opcode ||
            !XGetEventData(dpy, cookie))
            continue;

        if (cookie->evtype == XI_RawMotion)
                print_rawmotion(cookie->data);

        XFreeEventData(dpy, cookie);
    }

</pre>
> Note: These events make use of the [Xlib cookie](http://who-t.blogspot.com/2009/07/xlib-cookie-events.html).

To compile this program and run it use the following command:
<pre> 
gcc -o find-pressure find-pressure.c -lX11 -lXi && ./find-pressure 
</pre>

Here is a single example event output by this program:

<pre>
 device: 16 event type: 17
 raw valuator 0: 21519.000000
 raw valuator 1: 11600.000000
 raw valuator 2: 65536.000000
 raw valuator 3: 16.000000
 raw valuator 4: 12.000000
 raw valuator 5: -900.000000
</pre>