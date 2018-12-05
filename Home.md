# Welcome to the JAERO wiki!

**Sign in and add some pages to help others out.**
**To the left you will see the entries so far.**

### A program to demodulate and decode Classic Aero SatCom ACARS signals

JAERO is a program that demodulates and decodes Classic Aero ACARS (Aircraft Communications Addressing and Reporting System) messages sent from satellites to Aeroplanes (SatCom ACARS) commonly used when Aeroplanes are beyond VHF range. Demodulation is performed using the soundcard. Such signals are typically around 1.5Ghz and can be received with a simple low gain antenna that can be home brewed in a few hours in conjunction with a cheap RTL-SDR dongle.

In the advent of MH370, Classic Aero has become a well-known name. A quick search on the net using “Classic Aero MH370” will produce thousands of results. The Classic Aero signals sent from satellites to the Aeroplanes are what JAERO demodulates and decodes.

There are different types of Classic Aero, the main difference being speed. JAERO demodulates the two slowest speeds of 600 bps and 1200 bps as well as the faster rate of 10500 bps. After the signals have been demodulated the ACARS messages are displayed.

![jaero](http://jontio.zapto.org/hda1/jaero-images/smalldish.png)

### User Documentation

* [Running Multiple Instances](https://github.com/jontio/JAERO/wiki/Multiple-copies-of-JAERO)
* [JAERO Settings Window](https://github.com/jontio/JAERO/wiki/Settings)
* [Virtual Audio Cables | Piping Audio to JAERO](https://github.com/jontio/JAERO/wiki/Virtual-Audio-Cables)
* [Can't find or load all the libraries necessary for aeroambe. You will not get audio.](https://github.com/jontio/JAERO/wiki/ERROR:-You-Will-Not-Get-Audio)