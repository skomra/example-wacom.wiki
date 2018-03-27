### Touch ###

For touch, we can use almost exatly the same method. In the code for the pen we'll just substitute "touch" for "stylus". The valuators available from the a touch device on an opaque tablet are 'Abs X' and 'Abs Y'. 

### Pad Events ###

For pad, if you wanted to directly read button presses you'd have to have the compositor ungrab the pad device, the feasability of this is low for applications distributed to users. It would be more realistic when the OS is controlled by the develoer. GNOME for example maps the ExpressKeys to keys and key combinations. 

The ExpressKey ring's valuators will be available with the "Abs Wheel" valuator. The Wheel has a resolution of 1 and a range of 0-71. Pad strips are available on a few devices in the same manner.