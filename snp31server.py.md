
                        _______  ___                                                       
      ______ ____ ______\____  \/_  | ______ ______________  __ ___________  ______ ___.__.
     /  ___//    \\____ \ _(_  < |  |/  ___// __ \_  __ \  \/ // __ \_  __ \ \____ <   |  |
     \___ \|   |  \  |_> >      \|  |\___ \\  ___/|  | \/\   /\  ___/|  | \/ |  |_> >___  |
    /____  >___|  /   __/_____  /|__/____  >\___  >__|    \_/  \___  >__| /\ |   __// ____|
         \/     \/|__|        \/         \/     \/                 \/     \/ |__|   \/     

# Introduction
Despite having the most catchiest name ever, `snp31server.py` is also amazingly impressive.  Not only does it run a small SNP 3.1 server, if you run it on MacOS or certain supported variants of Linux, it will display actual on-screen notifications using the operating system's native tools as well.

# Setting Up
snp31server.py can be [cloned from GitHub](https://github.com/fullphat/snarl_network_protocol/tree/master/snp31server.py).  It requires Python 3 to run, so you need to make sure that's installed first.  Once that's done, you should be good to go.

# Launching
From a Terminal window, run:

_python3.**x** snp31server.py **[port]**_

Where **x** is the version of Python 3 you downloaded, and **[port]** is the port to listen for incoming connections on.  If no port is specified, 9887 is used.

So, if you're using Python 3.6 and you want to listen on port 6060, you'd enter:

`python3.6 snp31server.py 6060`

# Testing
You can use various different tools to test connectivity.  If you have a Windows machine available, you could try [SNP31send](https://github.com/fullphat/snarl_network_protocol/wiki/SNP31send) (included with Snarl 5.0), as follows:

`snp31send -F 192.168.1.1 6060 -F -s "Sent from my Windows 7 PC" -t "Hello, world!" -i stock:misc-chair`

Will, on macOS, generate something like this:

![Hello, world!](http://fullphat.net/docs/snp31server/from_windows_2.png)

You can also configure the [Notification Pump](https://github.com/fullphat/snarl/tree/master/5.0/demos/NotificationPump) demo (also included with Snarl 5.0) to forward notifications to the server.

![Quote Of The Day](http://fullphat.net/docs/snp31server/quote_of_the_day_2.png)

Note that neither of these examples need Snarl to be installed!

# Limitations
Only forwarded and anonymous notifications are supported, all other commands will be ignored.

On macOS, the server relies on private Apple APIs to replace the application icon with its own - this functionality may be removed in subsequent releases of macOS.







