This occurs on XServer XSDL, other not tested.
![Polybar hates anyone with no monitor](https://media.discordapp.net/attachments/471906182152454164/471906383168667658/2018-07-26-120209_354x57_scrot.png)

This happens because XServer XSDL doesn't set a default monitor or made it active. It's a very easy fix, you just need to make the XServer XSDL monitor active.

You can fix this by doing this:

Install xorg-xrandr and type this command in a terminal (I'll explain what this command do below): `xrandr --output default --auto`

`--output default`: set the monitor you'll going to perform action, in this case is 'default'

`--auto` : tell xrandr to set the monitor resolution to (preferred) maximum resolution.

After typed in the command, you can now have fun with polybar or anything that wants to see a real monitor.

![Yay, polybar!](https://media.discordapp.net/attachments/471906182152454164/471909352350154752/2018-07-26-121855_1280x720_scrot.png)