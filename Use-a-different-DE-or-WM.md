Since the DE inside Linux Deploy setup are just only popular and most used Desktop Environments, and some people would love to run Linux Deploy, good news, it's possible.

Go to the configuration box in Linux Deploy app, and set the DE to "Other", this way you can set your own Desktop Environment/Window Manager.

Click Configure, and wait.

When it's done, start up and SSH to your Linux Deploy box.

Edit ~/.xsession, and the setup is pretty much like .xinitrc, so whatever you do like "exec i3", you would normally put it in .xinitrc, but instead, put it in .xsession.

Now click start on the Linux Deploy box again, and you'll be running your favorite WM/DE!

Be warned that for a WM (like i3, bspwm,..), you pretty much need a keyboard to interact, so if you're going to make your setup truly portable (like no keyboard/mouse), don't use it.