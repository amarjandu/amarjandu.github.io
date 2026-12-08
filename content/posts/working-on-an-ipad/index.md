---
title: Working on an iPad
date: 2026-12-08T07:18:09-0800
tags:
  - work
  - compute
  - remote
  - rex
  - programming
  - public
---

## Background

Alright so about a year ago things started changing with how good LLMs are at spitting out code.
With that there has also appears to be a ramp up of people that have been interested in home-labbing, myself included.
Because there has been a need for people to use remote machines as inference providers, there has been a ton of energy put into reworking Terminal Multiplexers.
We are kinda riding off that wave at the moment.

## Hardware

Alright so where we at?

- unifi long range router (Mango MG1300 is banned by the FCC)
- iPad Mini 6th Gen
- Apple Keyboard (would pref. a thinner split w/ trackback, but ehh)
- 10k miAh battery tank (USB-C PD)
- Foldable Tablet Stand (KG310)
- cheapo “molle pouch from aliexpress”

![it-fits-it-ships](IMG_2990.jpeg)
The right angle usb-c connectors came in clutch, you can have everything powered up, and the bag closed.

## Software

- VPN Access back to home
- Rex Multiplexer (having fun w/ beta version of this)
- Obsidian

## What pisses me off

Apple keyboard and lack of ability to change keybindings at the hardware level.
I would really want to have VIM navigation bindings burned at the hardware level for this thing… My hands are too large for the little navigation arrows in the corner, it hurts to use.

FCC bullshit of banning hardware due to trade wars… common guys don't be lame, compete…

## What I love

Being able to access the network at home. The unifi hardware has been very nice, it runs hella hot, but whatever I guess…
It’s nice to be able to shoot connections back through the home network, and access dev stations in that network.
It’s also nice to not have networks snooping on your traffic all the time, I noticed that [[https://dnscheck.tools]] has pretty consistent failures on 5G in DNS Security while in South Each Asia, so I was often connected back home, unless there was an issue with performance…
The cheap ass $3 pouch bag thing I got on ali-express, its convenient to grab out of the backpack and slap onto the xray machine, or hang up all the hardware and use it.

![floating](IMG_2635.jpeg)

I think I finally found a use for this little hook thingy, I still have no idea what this is, but these carabiners and 550 cord works perf.

The ergonomics are so much better than using a 14” MacBook Pro, god forbid your IT department issues out 16” units, because those fuckers don’t fit anywhere. (save the money guys, get the 14” units)

![hands](IMG_2992.jpeg)

My arms are long, but they extend under the iPad display, so i get a more natural posture in the chair. yay for not having to sit like a little shrimp.

## Some rough edges

Alright WireGuard speeds are a little slow, in the air its ~800ms, which at the moment, is not good w/ REX its kinda locking up the UI.
Which I think is how the data is being streamed between the applications.
I assume that the guys at Superlogical will look into this, perhaps they will do something similar to how MOSH works with state over UDP.
(edit: after speaking to some people on Discord, the solution might involve `local echo`)

Did I mention the keyboard on iPadOS is kinda shit. you can do `<prefix>+<key>` commands, which is nice to have on macOS.

## Thoughts on performance

![performance](Pasted%20image%2020261206091452.png)
So I think the underlying applications need to support higer latency when interfacing with remote machines.

If the applications cannot adjust to the latency issues, then having a [micro-computer that runs linux around with you](https://flipper.net/pages/flipper-one) seems like a doable option.

There is also [https://orchardlinux.org/omarchy-a](https://orchardlinux.org/omarchy-a) which is around, but because its piggy backing off of jailbreak exploits, it seems like its a little far off. It’s a shame, the iPad hardware seems powerful enough to run these applications…

What a fun time for compute.
