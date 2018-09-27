# C-Band on a raspberry Pi

Rasmus Has been kind enough to document how he got JAERO working on a raspberry Pi...

> First a bit of explanation on how the hardware is setup, i use a 2.4m C-Band dish with a C1W-PLL LNBF from Titanium Satellite. The LNBF gets powered by a DVBSky S960 USB receiver that runs through a 2way splitter where one side lets the power from the S960 run through to the LNBF and the other side, where only the signal runs through, to the SDR.
I made a little ilustration to explain it better:
>
> ![cbandpisetup](../assets/cbandpisetup.png)
>
>A bit on the software side, i use DVBlast to activate the DVB-S receiver so that it sends 14v to the LNBF, GQRX for receiving the audio and JAERO to decode the audio. Dump1090 is used for ADS-B decoding and lastly Virtual Radar Server is used to create a a merged feed to get both sources to show on the same map.
>
>Getting JAERO to run is actually quiet simple thanks to Martin Hauke who compiled it to run on the PI. I chose not to use openSUSE cus' i'm not to familiar with it, and went with the much more commonly used Raspbian OS.
>
>I'm running it on the Pi3, but the 3B+ model(that has a higher clocked CPU) would be recommended. It runs, but only if have the windows minimized otherwise the audio begins to crackle.
>
>
>
>Install gqrx first, then run the following commands
>```
>sudo apt-get install pulseaudio qtmultimedia5-dev libqt5multimedia5-plugins rpm2cpio -y
>wget http://download.opensuse.org/repositories/home:/mnhauke:/sdr-devel/openSUSE_Leap_42.2_Ports/armv7hl/jaero-1.0.4.6-7.1.armv7hl.rpm
>rpm2cpio jaero-1.0.4.6-7.1.armv7hl.rpm | cpio -idmv
>mv usr JAERO
>cd JAERO/bin && ./JAERO
>```
>
>![2018-09-22-161618_1280x720_scrot](../assets/2018-09-22-161618_1280x720_scrot.png)
>
>![Screenshot_2018-09-22_18-10-08](../assets/Screenshot_2018-09-22_18-10-08.png)

JAERO can also be compiled on the pie itself. You would have to install things like qmake, qt-base, gcc, libcorrect And other bits and pieces. However, once you've done that compiling procedure is typing `qmake` `make`. I have noticed the current version 1.0.4.7 needs a bit of changing of the .pro file to get it to compile properly on Linux; it's missing a couple of lines.
