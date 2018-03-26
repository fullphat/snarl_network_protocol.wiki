
![BeOS](http://fullphat.net/docs/snp/beos.png)

## Overview

BeSnarlNotify is a SNP 3.1 client written in C specifically for BeOS and Haiku.  As it's C, the code itself should be highly portable to other platforms, however we would recommend you use [snp31send.py](SNP31send.py) instead if the platform you're targeting supports Python.

## Download

You can find BeSnarlNotify [here](https://sourceforge.net/projects/snarlwin/files/SNP/Clients/BeOS/BeSnarlNotify/), and we hope to get it onto [HaikuPorts](https://github.com/haikuports/haikuports) some time in the future.

## Running

Launch BeSnarlNotify from the terminal using:

    BeSnarlNotify {args}

## Supported Arguments

|Switch|Description|
|----|-----------|
|`-a`|Application Identifier.  If not specified, `net.fullphat.besnarlnotify` will be used.|
|`-h`|Host name or IP address to send the notification to.  If not specified, `localhost` will be used.|
|`-p`|Port to send the notification to.  If not specified, port 9889 will be used.|
|`-t`|Notification title.|
|`-b`|Notification body text.|
|`-i`|Notification icon.|
|`--verbose`|Causes the returned message to be displayed on the screen.|
|`--quiet`|Suppresses screen output.|




