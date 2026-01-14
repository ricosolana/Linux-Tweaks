# Enabling max GPU power (Windows / Linux)

## Windows 10 is 90% incompatible

Windows 10 is not fully compatible with 2025 Legions. Before drivers / updates, the following are completely broken:
- Keyboard (buttons dont work)
- Touchpad (no mouse or clicking)
- Audio (no sound)
- Wifi (luckily wired ethernet still works)
- Display Brightness (stuck at the default)
- Display Resolution (stuck at default resolution)

After applicable drivers and/or updates, only the audio, brightness, resolution worked (cannot recall whether kb/mouse functioned). WiFi wouldn't work.
On Lenovos support website listing drivers, they specifically only list Windows 11, and make zero mention of Windows 10 compatibility.

With Windows 11, everything worked either following updates or driver installations.

Legion Vantage is a smokescreen. I would otherwise classify it as bloatware, but it is seemingly needed for some bios features (more testing needed), such as FN + Q (change performance modes).

Please try to avoid downloading Lenovos software. I only did it because I was getting super desperate for solutions after spending so much time on this.

Easily check your bios version and/or serial number with (*check)
> `msinfo32`

## Linux max GPU power

Doing a Google search will not give you a 100% answer, and often instead lead you around a circle.
- "legion linux enable dynamic boost powerd"
- "where to copy nvidia powerd to"
- "legion Failed to enable unit: Unit file nvidia-powerd.service does not exist."
- "linux mint dynamic boost to 140w 5070 ti not working no powerd"

The only meaningful answers I could find were https://www.reddit.com/r/linux_gaming/comments/1ezfww9/how_to_enable_dynamic_boost_on_linux_mint/

Ensure that the Legion power mode is set to 'Performance' (Quiet / Balance / Performance), denoted by a RED LED during boot. Changing this mode can only be done inside **Windows 11**. Pressing `FN + Q` cycles through modes.

Make sure you do perform the step above. Otherwise, you will be capped to 95w or whatever lower TGP of your GPU.

One could technically use https://github.com/johnfanv2/LenovoLegionLinux to gain native bios support in Linux, but using 3rd-party software to talk to your bios seems kinda funky to me. 
I do like the idea though and wish more companies were open with software.

> systemctl enable --now nvidia-powerd.service

If error (`Failed to enable unit: Unit file nvidia-powerd.service does not exist.`), take note of your GPU driver (in my case, 580):

> `sudo cp /usr/share/doc/nvidia-kernel-common-580/nvidia-powerd.service /etc/systemd/system/nvidia-powerd.service`

Then try to enable the service again:

> `systemctl enable --now nvidia-powerd.service`

Run `nvidia-smi` to confirm the max TGP of your GPU is applied.

Helper script to log wattage over time if running in Unigine or other benchmark for further confirmation.

```bash
#!/usr/bin/env bash

# Loop forever
while true; do
    nvidia-smi --query-gpu=timestamp,power.draw,power.max_limit --format=csv

    echo "----------------------------------------"
    sleep 5
done
```

I was also experiencing extremely slow boots and/or wake from suspend. I switched drivers from 580 -> 570 -> then back to 580. 
Seemingly, there are no more issues with delayed wakes/boots.

Display bios version:

```
sudo dmidecode -s bios-version
```

Lenovo Legion latest bios

Bios version `Q6CN31WW` features the ability to disable power LED. This only applies while the machine is running. The LED still breathes in and out during suspend.

## Old

<strike>
sudo cp /usr/bin/nvidia-powerd /etc/systemd/system/nvidia-powerd.service

systemctl enable --now nvidia-powerd.service

^ note the .service (might need to be removed on either)

------------------

rico@rico-Legion-Pro-5-16IAX10H:~$ cat /usr/bin/nvidia-powerd^C
rico@rico-Legion-Pro-5-16IAX10H:~$ ls -la /etc/systemd/system/nvidia-powerd.service 
-rwxr-xr-x 1 root root 2366096 Jan 14 10:42 /etc/systemd/system/nvidia-powerd.service
rico@rico-Legion-Pro-5-16IAX10H:~$ rm /etc/systemd/system/nvidia-powerd.service 
rm: remove write-protected regular file '/etc/systemd/system/nvidia-powerd.service'? y
rm: cannot remove '/etc/systemd/system/nvidia-powerd.service': Permission denied
rico@rico-Legion-Pro-5-16IAX10H:~$ sudo rm /etc/systemd/system/nvidia-powerd.service 
rico@rico-Legion-Pro-5-16IAX10H:~$ sudo cp /usr/bin/nvidia-powerd /etc/systemd/system/nvidia-powerd
rico@rico-Legion-Pro-5-16IAX10H:~$ systemctl enable --now nvidia-powerd.service
Failed to enable unit: Unit file nvidia-powerd.service does not exist.
rico@rico-Legion-Pro-5-16IAX10H:~$ systemctl enable --now nvidia-powerd
Failed to enable unit: Unit file nvidia-powerd.service does not exist.
rico@rico-Legion-Pro-5-16IAX10H:~$ 

sudo cp /usr/share/doc/nvidia-kernel-common-580/nvidia-powerd.service /etc/systemd/system/nvidia-powerd.service
	
	^ this one bumps from 75w to 95w

	still capped at 95w when stressed though

	(currently in quiet mode)


switching to performance (RED) mode within windows 11, then switching back to linux

doing nvidia-smi in linux mint now shows 115w (while no load applied to GPU)

---

YUP!!! this worked.

legion thermal mode (via Win11) MUST be set to performance, alongwith dynamic-boost (powerd) enabled

---------

now, trying with 570 driver:

downgrading still seems to have super long black screen boot on restart with the 570

hold on, I just shut down, and the boot time was very short

...

yup, the 570 driver is fast on both fresh boots and restarts

---

now to truly test the 580:

ok, just realized that nvidia prime was on-demand (gpu semi-off)

> sudo prime-select nvidia

just restarted following this, reboot was fast~

shutdown and reboot is fast
</strike>
