---
title: Fixing a Broken Raspberry Pi 5 with "RP1 not found" Error
tag:
- tutorial
- hardware
- personal
- homelab
- raspberry-pi

excerpt: Apparently, one missing 0.1 uF capacitor is enough to nuke a whole Raspberry Pi.
---

Back in my [Fallout](/blog/hackclub-fallout) blog post, I mentioned that I broke my Raspberry Pi 5 after installing a new set of active cooler. It couldn't boot properly to the OS. Instead, the Pi would flash the green LED 4 times long and 3 times short. The [official documentation](https://www.raspberrypi.com/documentation/computers/configuration.html#led-warning-flash-codes) suggests that this error is caused due to its "RP1 not found".

RP1 is a chip built into later-generation Raspberry Pis to manages its peripherals[^1]. It looks like this ([source of image](https://www.raspberrypi.com/news/rp1-the-silicon-controlling-raspberry-pi-5-i-o-designed-here-at-raspberry-pi/)):

![RP1 Chip](/blog/image/rp1.png)

Now, here's the thing. The problem associated to the communication error could've been anything from broken solder joint(s), broken trace(s), etc etc. The possibilities are endless. However, I didn't want to give up my Raspberry Pi just yet because:

- Its price at the moment is now apparently at least 3x the original price of mine (likely due to the AI boom-caused RAM shortage)
- Re-setting my homelab will take a considerable amount of time, especially if I switch to an x86_64 computer (I'd have to reinstall the OS itself)
- I know that most hardware failure is attributed to the simplest problems that could be fixed within an hour

I dug around the internet to see if anyone has encountered something similar—and indeed, [someone on YouTube](https://www.youtube.com/watch?v=aZe5oi6VeQk) posted something very similar to my case: a broken Pi with "RP1 not found" error after changing its heatsink. That person's problem turned out to be a missing capacitor near the RP1 chip.

Apparently, I did find a missing capacitor near the RP1 chip as well! I wasn't really sure if it was missing right after my cooler change, though. I blasted my heat gun to the RP1 area right after I encountered the Pi's error. I thought that that's when I had knocked out the capacitor, and that the missing capacitor wasn't the actual culprit.

I didn't have much choice other than to soldering the capacitor back, though. I bought myself some 50 of 100 nF 0201 SMD capacitors. Yesterday, I soldered the missing capacitor with a knife tip soldering iron, some solder paste, and a fine set of tweezers. It was my first time soldering something as small as an 0201 component. It wasn't as bad as I thought, honestly—even without a heat gun[^2]. My eyes are still good enough too for me to not rely on a soldering microscope.


![Image showing the missong capacitor being soldered](/blog/image/rp1-soldering.jpg)


I then cleaned both sides of the board with some IPA. And.. voilà! The Raspberry Pi was revived.

[^1]: [https://www.raspberrypi.com/documentation/computers/io-controllers.html](https://www.raspberrypi.com/documentation/computers/io-controllers.html)
[^2]: I do actually own a heat gun but I prefer to use a soldering iron when it's still possible because I can easily control where the heat actually goes.
