---
title: "DVI Feather Terminal"
date: 2026-12-12T17:05:23-06:00
draft: false
toc: true
images:
tags: 
  - rp2350
  - dvi-feather-terminal
  - emulation
  - vintage-computers
  - ai
---

# Can it be done? 

>  "Your scientists were so preoccupied with whether or not they could, they didn't stop to think if they should."
>  -- Dr. Ian Malcolm (Jurrasic Park 1993)

In my day job, I work as a Software Engineer in a relatively large company. These days, that implies that I'm stuck using AI, one way or another, on a daily basis for a number of non-trivial and complex tasks. For better or worse, the title of Software Engineer seems to have morphed into something more akin to a technical project/product manager. Or, more precisely, the person who understands the way things are supposed to work, can give direction to a project, and keeps the AI on track to actually build something worthwhile. However you view the tools, they are still just tools and likely aren't going away even if NVIDIA and it's ilk populate the corporate graveyard with their deflated, corpses.

Personally, I'm kind of torn, but I need to understand how to use these tools and use them well, or I'd be remiss in my duties as a somewhat senior SWE. My particular approach to accomplishing that tends towards using those tools in an environment where the consequences of screwing up are low and I have a lot of freedom to experiment, on my own accounts and resources of course. That practice has served me well and informed how I use tooling from kube, to Java, to bash, and now to AI in my day job.

Hence this particular addition to the world of AI created software that I've been burning tokens on for the last few months. Hopefully it doesn't come across as complete Slop as I've had it actually running regularly on physical hardware for almost that entire time.  It does heavily use AI and I have done very little digging into the code beyond a few fixes here and there. My role has mostly been in validation, designing and building the hardware itself, organizing and directing the work, and playing with the resulting "toy" at the end to make sure it actually works.

# Where things got started...

I came across an interesting bit of kit called the [Friendly Z80](https://friendly-fz80.com/index.html) and found them for sale on E-Bay. It's an interesting little machine that uses a Teensy 4.1 as a core, with standard VGA output and a number of other interesting features that make it a fun toy. It has two, full size SD-card slots on the front that behave as though they are an analog for actually floppy disks and is reasonably performant, with a patched version of MP/M and a number of old school CP/M-80 applications. Overall a fun little toy to play with and it happens to come with an in depth book on all of its features.

But it has a few warts that make it less than ideal for what I wanted. In particular that VGA output and the way that it handles SD-Cards. The original firmware that comes with it only allows you to put a single "image" on an SD-card. This is fine if you want the aesthetic of floppies, but somewhat wasteful with modern cards. The VGA output is also a bit problematic if you don't happen to have a monitor that accepts VGA. I do, but almost everything else I have only works with HDMI or DVI inputs and 15 pin VGA is becoming harder and harder to come by as time passes.

It's still a fun little machine to play with and I would recommend it to anyone interested in a more "faithful" rendition of the vintage experience. For me, I was looking less for that and more something I could tinker with a bit more.

# My own take...

{{<
    figure src="images/original-hardware.jpg"
    title="My original Pico 2 based board for experimentation."
>}}

I've known for a while that there are a number of different little emulators that rely on RP2040 and RP2350 boards out there. There are also a large number of boards out there that can be used for these emulators relatively unchanged or with little additions like a [DVI Sock](https://www.adafruit.com/product/5957). I like playing with vintage hardware and software and have a small collections of vintage Tandy, Compaq, GRiD, and Mac computers stacked around the office. As much as I find the actual vintage stuff interesting to work on, it's tricky to find room and time to pull it out and get it up and running. Embedded systems and electronics, mostly digital, are also a hobby of mine so seeing just how much I can pull out of one of these tiny boards fits pretty well with where I like to play.

I went looking for an existing bit of hardware and came across a number of different boards out there. The initial setup I used is in the pictured above. I'd played with DVI out on an RP2040 before and quickly outgrew it's available RAM and performance characteristics. So I switched to an RP2350 board. For what I wanted I needed:

* An RTC
* USB Host support, preferably using the hardware on the RP2350 chip rather than bit-banging it off of digital GPIO pins.
* SD-card support of some kind.
* At least one serial port.
* Possibly PSRAM support.
* A nice way to expose the GPIO pins that aren't used.
* HSTX pins properly routed/exposed for use with DVI/HDMI.

Most of these are available in a number of different boards but not usually all of them. The biggest issue was usually the HSTX pins or the USB Host setup. (Adafruit's Fruit Jam)[https://learn.adafruit.com/adafruit-fruit-jam/pinout] board is almost perfect but requires bit-banging USB to use it's onboard up and USB-A ports. The [HSTX feather](https://www.adafruit.com/product/6000) has an on board LI-PO charger that I don't want or need and requires a couple of other boards to get the HDMI port, SD-Card, and RTC. With PSRAM added and a powered USB-On-The-Go adapter it can work, but is a little clunky. I looked at Spark Fun's similar boards, but couldn't find one that had all of the HSTX pins available. There was one [Waveshare board](https://www.waveshare.com/rp2350-pizero.htm) that almost fit the bill, but the HDMI port wasn't on the HSTX pins which throws away so much CPU as to not be worth it long term.

The closest I found to what I wanted were a couple of boards only available as schematics:

* [PicoTop](https://github.com/7west/PicoTop)
* [Frank](https://frank.rh1.tech/hardware/)

The PicoTop is close, and I almost went that route but ultimately decided against it. Mostly because I liked the Frank better. Particularly the [Micro Frank](https://github.com/rh1tech/frank-archive/tree/main/microfrank) which appears to on be on their archived list. If you look around online, there a several firmwares available for various vintage systems from NES, to Apple, to old DOS systems. They are designed to be sourced and built by hand from a bare board.

While I could probably have pulled that off, the idea of hand soldering an RP2350 was a bit too much for me. It was also missing an RTC. So I went through the design by hand and reworked it to come up with my [own version.](https://github.com/arlaneenalra/pi-pico-boards/tree/main/reworked/frankless) This version has been refactored to allow for PCBA from JLCPCB as much as possible. There are a few components, such as the Audio DAC and a couple of the switches that I couldn't find so those are still hand soldered. I also had to change out a few things for equivalent parts that I could actually get from JLCPCB. In the end I wound up with:

{{<
    figure src="images/bare-hardware.jpg"
    title="Bare Frankless Frank board."
>}}

I went with the name "Frankless Frank" mostly on a whim because it was a "Frank" based board but not one of the mainline ones. One order of boards from JLCPCB later and I had five of these little monsters, a 3d printed case, and a place to play with my firmware.

# The Firmware

The best way to learn about what the Firmware does is to check out the [user's guide site](https://the-next-bug.github.io/dvi-feather-terminal/) and associated [github repo.](https://github.com/The-Next-Bug/dvi-feather-terminal) As I said, this project uses AI heavily. I did the circuit board re-layout and adjustments by hand, with a bit of AI assistance for code review. And had Claude generate the OpenSCAD design for the case. Fair warning, if you see listings for small acrylic rods on Amazon, they have the dimensional accuracy of an axe cut.

I've tested on a several HDMI input monitors with some degree of success. The only thing that has really complained about video modes has been a cheap HDMI capture devices that really really doesn't like it when I switch resolutions on the feather.

Once you flash your RP2350, the firmware can pretty much do everything else. It has several CP/M images embedded in the firmware to play with and it's pretty simple to move files into and out of the system with a usb flash drive or just by plugging the SD-Card into a modern computer.

Updating is as simple as copying a firmware file to a USB stick (or the SD-Card) and running a command in the setup screen.

I do have a carrier board of an ESP-12F or ESP32-C3-12F equivalent board that can be used to make the on-board hardware serial port a "wifi" base one. There's a custom build of [Zimodem](https://github.com/bozimmerman/Zimodem) that the firmware doesn't embed but is configured to install. You can find all of it in the release zip files on the github repo.

The current setup let's you run as a serial terminal (with hooks to let the Zimodem board do ssh or telnet) or a Z80 based CP/M machine that can use the wifi module for printing to an IPP based printer or as a serial modem etc.

The firmware is still under active development and I hope to expand on what it's capable of over time. All that to say, give it a try and see how you like it.
