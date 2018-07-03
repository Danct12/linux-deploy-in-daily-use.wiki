# Unfortunately, this will not work for non-rooted users.

After you installed Linux on Linux Deploy, you find that the it's only running on a thread when you check gnome-system-monitor (or any task managers), and it's driving you crazy because how painful it is to use.

Actually this is not meefik's fault, but rather your phone is doing it's battery saving job, but it's also an easy way to get around that.

The only thing you need is to install [Kernel Adiutor from Google Play](https://play.google.com/store/apps/details?id=com.grarak.kerneladiutor)

After you have installed it, launch the app and go to the Thermal section, then disable "Core Control".

![Thermal config](https://cdn.discordapp.com/attachments/370595587097362456/463619407852077077/Screenshot_Kernel_Adiutor_20180703-150616.png)

And go to "CPU Hotplug" section and disable it (if you can), but if your phone is using Qualcomm CPU, you can't. #blameqcom. Because of this, the only thing you need to change is "Busy Down Threshold" and "Busy Up Threshold", change it to 0.

![CPU Hotplug](https://cdn.discordapp.com/attachments/370595587097362456/463619408523427840/Screenshot_Kernel_Adiutor_20180703-151749.png)

Now you have full access over cores you want to turn on and off, go back to CPU and all cores on (if you want to). And set CPU governor to whatever you want, but if you want full performance, just set it to "performance", and you can also alter the clock speed.

![](https://cdn.discordapp.com/attachments/370595587097362456/463619407852077079/Screenshot_Kernel_Adiutor_20180703-151649.png)

Now start Linux Deploy and check gnome-system-monitor, and try `dd if=/dev/zero of=/dev/null &` 8 times if you have a octa-core processor to see if it's working. You can abort the stress test by `pkill dd`
![tehe!](https://cdn.discordapp.com/attachments/370595587097362456/463622850574680065/Screenshot_XServer_XSDL_20180703-153123.png)

And if I want to revert the changes, it's easy, just reverse the settings that you changed, or even easier, just reboot the device.

## WARNING:
**This might increase heat and will consume more battery power, so if you want to save battery, or don't want it to be too hot, be careful with the settings.**

## DISCLAIMER:
**I will not take responsible if your phone burst into flames or turned into something that is usable as a brick.**