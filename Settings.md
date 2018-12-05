# JAERO Settings

Here is a basic overview of settings available to JAERO with a short explanation of what each one does and how to use it.

![JAERO Settings Window](https://i.imgur.com/9fnAC8s.png)

### Do Not Display SU Types
Enter SU types you wish to hide from the SU tabbed window (*Requires edit, needs more detail)

### ACARS Window
The ACARS window (tab) is where you'll see incoming ACARS messages.
You have the option to drop messages that are not of interest to the casual monitor (ie: text messages)
Play a beep tone on a multi-line message (usually something of interest)
or enable the UDP server which allows you to export this data to another application in real time for ACARS processing.

### ADS Data Output
Enable the ADS Data server to allow external application processing (*edit, requires more details)

### Logging
Allows you to set where your logs are stored, this includes .txt ACARS logs and .ogg audio files for C-Channel calls if Aeroambe is present.

### Database
The location of your aircraft database and where to update from.
It is recommend you download an update on first run.

### Soundcard
This is for audio INPUT, output is determined by your computers default output device. The input seen here is for setting the source of data either from a communications receiver or a virtual audio cable and SDR application such as SDR#

If you wish to run multiple instances and use multiple inputs check this page. [Running multiple instances](https://github.com/jontio/JAERO/wiki/Multiple-Instances)