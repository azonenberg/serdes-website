---
layout: post
title:  "Making a tiny FPGA + MCU SoM"
date:   2026-12-17 15:30:00 -0800
---

## How far can I take hand assembly?

I've been designing and hand assembling PCBs since graduating from breadboards to DIY-etched 1- and 2-layer designs in early 2010. My earliest designs were pretty basic - typically a PIC MCU and a handful of external components, mostly 0805 passives.

This is one me and my roommate worked on together, etching at the RPI electronics club lab and hand soldering.

[![Yellow FR4 PCB with no soldermask and flux residue everywhere, home etched with fairly poor resolution](/assets/first-board-800.jpg)](/assets/first-board.jpg)

Before long, I started improving density and making smaller boards. This one here is a FTDI USB-serial chip to 5V power and 5V TTL TX/RX signals on a single layer board.

[![Small home-etched PCB with an FT232R, mini USB port, and a few passives](/assets/ftdi-board-800.jpg)](/assets/ftdi-board.jpg)

I did a handful of designs at ExpressPCB (one of the common low-cost PCB shops of the era) but they only gave you a good price for a single, fairly large, 2 or 4 layer, standard sized board with SnPb HASL finish. Anything else cost more or was simply impossible, and you had to use their proprietary VB6 CAD software which was... not very good, to say the least. No DRC/ERC whatsoever, internal layers had to be solid planes except for via antipads, etc.

Eventually I discovered KiCAD (this was back in the version 3-4 era) and started doing boards on the group panel order run by the DorkbotPDX hackerspace - which you might know today as OSHPark.

After several other small projects, I made what was for quite a while my highest density design: a board that fit on a dime bare and a quarter assembled, containing a FT232R in QFN, a bunch of 0402 passives and LEDs, and a pin header.

[![Top side of tiny USB-serial board](/assets/ftdi-mini-top-800.jpg)](/assets/ftdi-mini-top.jpg)

[![Bottom side of tiny USB-serial board](/assets/ftdi-mini-bot-800.jpg)](/assets/ftdi-mini-bot.jpg)

I mostly stopped going smaller at this point. I had gotten into FPGAs and big powerful MCUs in large BGA packages, and OSHPark had fairly large drill/via specs and only four layers which meant that it was either impossible to use smaller parts (e.g. 0.5mm BGA) or there was simply nothing to gain because the traces and via area dominated the component size (e.g. passives smaller than 0402).

From time to time I worked on designs made at other fabs like JLC or Multech that used 0201 passives on the back side of fine pitch BGAs, but that was mostly it. Using higher end design rules was expensive and rarely needed for the sorts of things I did, so I only did it for large FPGA designs that needed a lot of layers, or projects using weird parts that only came in fine pitch packages.

Until JLC introduced a low-cost HDI process that I just had to try out.

So I set up a little game for myself: Design and hand assemble a board that was absurdly small, but did something useful (i.e. a single passive didn't count). Use only 0201 passives (I suppose I could have used 01005, but I expected the passive area to be dominated by decoupling capacitors which don't shrink all that well) and wafer-level chip scale packages (WLCSP, basically a bare piece of silicon with solder bumps on it - the smallest IC package possible).

## What to build?

Up until recently, I had mostly been an AMD/Xilinx FPGA shop. But two of Xilinx's recent strategic changes have caused me great concern and led me to begin looking at alternatives:

* The newest parts were all either SoC FPGAs (Versal) or cut-down versions of them (Spartan U+) and strongly encourage or mandate the "block design" flow to do anything with them. I am very much not a fan of this architecture and workflow, I prefer to write RTL for a dedicated FPGA and then attach a MCU or SoC via some kind of external bus interface. In general it appears that pure FPGAs of a nontrivial size are basically not on their roadmap anymore.
* Starting with 2026.1, Vivado is moving to a subscription model and removing a lot of features I rely on from the free edition. And the free edition is a one-year time-limited license which means they can rug-pull and cut it down further or move to an even more limited feature set in the future.

Looking around the landscape of alternative FPGA vendors, Efinix caught my attention as a promising candidate. The Trion family had comparable capacity to e.g. Spartan-7 but was significantly less power hungry at the cost of a bit of performance (SMIC 40LL vs TSMC 28HPL), while the Titanium family looked like it could be competitive with UltraScale+ (made on the same TSMC 16FF node with 16G SERDES currently shipping and 25G on the roadmap). Topaz was an in-between family that I looked at briefly but didn't seem to be a direct fit for any of my near term needs.

And the software is free and perpetually licensed. You only get one year of updates on your account and have to renew periodically, but that only locks out future downloads as far as I can tell (maybe it's so they can get a count of active developers or something? no idea). They can potentially rugpull and start charging for future versions but it won't deactivate old licenses, which in today's world of SaaS and proprietary software is realistically the best you can expect until/unless a reverse engineered F/OSS toolchain for them comes out.

The larger Titanium parts have CPUs (hard VexRiscV) but it's not a Zynq/Versal style CPU-centric boot flow, it's closer to the old Virtexes that had a PowerPC hard macro: the CPU is there as a peripheral to the FPGA, you can use it or not as you see fit. It doesn't have a whole SoC subsystem stealing a large fraction of your IOs, it doesn't own the boot process, and it doesn't even seem that it can reconfigure the FPGA. Much closer to my preferred flow of "FPGA that offloads complex state machines to a CPU" than "CPU with FPGA as a peripheral".

So I picked up dev kits for the Trion T20 and the Titanium Ti375 and began tinkering with them. Early results were promising. There were definitely a bunch of rough edges on the software, but that will hopefully improve over time (and the open source community is working on their own flow for them). The silicon seemed simple (LUT4 vs fracturable LUT6, no LUTRAM, etc) but capable. The periphery-netlist approach is a bit weird and I'm not thrilled at that side of the architecture. The clock tree is less flexible than Xilinx's, e.g. PLL inputs are dedicated pins that cannot feed the clock tree directly.

Overall, Efinix was taking what appeared to be a reasonable approach for a small team with limited resources trying to break into the FPGA game: focusing their efforts on the core FPGA fabric and mostly using third party IP for the rest. This gives a more ASIC/SoC style workflow to an extent: the DDR controller for example is simply a Synopsys hard macro with its own dedicated IO pins, if you don't need DDR you can't reuse them as GPIOs. But you also don't burn any FPGA fabric on the controller and PHY, there's no timing or IO planning constraints needed, and you just get a straight AXI interface off the hard IP.

Anyway, I had played with the devkits a bunch but before trying to make a "real" design using an Efinix part, I wanted to buy some bare chips and put them on a trivial board to make sure I wasn't screwing up anything obvious with strap pin configuration, try using my own JTAG dongles instead of the ones integrated in the devkits, etc. And the Trion T20 came in a very nice 8x10 ball 0.4mm pitch WLCSP as well as larger packages.

So I figured I'd combine the "I want to make something tiny" with the "I need to build a crash test dummy Efinix board" projects into one.

One other quirk I'm going to mention here because it's not super widely known and is quite unusual: Most FPGA vendors have cost-reduced versions of an FPGA that are just software limited with a different IDCODE fuse, e.g. the XC7A75T is the same die as an XC7A100T. Efinix does this too. But they also do the opposite, depending on package the same nominal part number may not be the same die! The T20 I'm using in this project is the `Q20` die, which is also sold as the T8 and T13. But if you buy a T20 in say the 324-ball BGA package, you're getting the `Q35` die instead (also sold as the T35).

## System architecture

After some exploration and thinking, I converged on [a design](https://github.com/azonenberg/misc-devboards/tree/master/t20-l431-som) with a T20W80 FPGA paired with a STM32L431 MCU in the 8x8 ball 0.35mm pitch WLCSP package, on a single sided SoM with 0.8mm pitch BGA/LGA pads on the underside.

The STM32 came up first and acted as both the main system MCU as well as the PMIC, controlling sequencing of the power rails as well as the reset and most of the config straps on the FPGA. It connected to the FPGA via a SPI bus (which reused most of the strap pins to save on scarce GPIO resources).

The whole module ran from a single external 3.3V supply, which directly powered the STM32. I then added a TPS22916 load switch to create a second 3.3V domain for the FPGA (since the FPGA power sequence requires the 1.2V core domain to come up before the 3.3V IO domain) as well as a LP3986 to produce 2.5 and 1.8V and a NCP139A to produce 1.2V. These are all LDOs since the overall consumption of the Trion is small and I was optimizing for area, not power efficiency.

Each of the power rails was controlled by an enable line on the STM32 but there's no PGOOD or ADC feedback. In retrospect having the power rails going to ADC inputs would have been convenient (and there's still potential to make such a connection on the carrier board) but oh well, too late.

The FPGA boots in SPI active mode from a Macronix MX25U3232F SPI flash in x1 or potentially x2 mode; I didn't hook up the IOs to run in quad mode since I wanted to make efficient use of the limited GPIO resources and the bitstream for the T20 is small enough that I felt quad mode would be unnecessary. The lack of quad mode pinning actually came in handy down the road, as it turned out.

Nobody seemed to make 3.3V SPI flashes in WLCSP; while very small DFNs were available the rules of the game I had set for myself called for using exclusively WLCSP so I had to use a 1.8V flash. This meant I had to run the FPGA's JTAG interface as well as the CRESET and CDONE lines at 1.8V. JTAG was easy to keep at 1.8V since there's a dedicated VCCIO pin on the JTAG connector; CRESET was driven by an open-drain output of the STM32 pulled externally to 1.8V by a resistor while CDONE was shifted from 1.8 to 3.3V by a 74LVC1T45 level shifter.

The T20 has a MIPI CSI interface on it that I had no interest in using, so I left it unconnected since it would have been annoying to fan out. DSI or raw D-PHY for a display I might have used, but cameras aren't something I normally find my projects using and the MIPI goes to a hard CSI IP that can't be used for any other protocol.

Finding a clock source for the FPGA took quite a bit of digging given the "only WLCSP" constraint, but ultimately I was able to locate a 16 MHz MEMS oscillator (SiTime SIT8021AI) that came in WLCSP.

All told, I ended up using 34 0201 capacitors (mostly 1 μF except for one 0.01 μF and three 4.7 μF 2.5V on the low voltage rails), two ferrite beads to isolate analog/PLL rails, nine 10KΩ 0201 pullup resistors, and eight WLCSP ICs.

I broke out nearly all of the IOs except for the MIPI and those used to connect the FPGA and MCU together (in retrospect, it would have been handy to break those out for both easier debug and to enable multi-drop SPI buses).

The FPGA broke out:
* 24 3.3V GPIOs (of 33 on package)
* Two PLL clock inputs
* Four direct (non PLL) clock inputs.
* JTAG

The MCU broke out:
* 39 total 3.3V GPIOs (of 52 on package)
* `BOOT0`
* `RST_N`
* `PA[8:0]`
* `PB[11:0]`
* `PC[5:0]`, `PC[15:8]`
* `PD2`
* `PH[1:0]`
* JTAG/SWD

## Layout

The overall board was 10.1 x 12.2 mm (123.2 mm^2) - small enough to fit on my thumb nail. All components were on the top side only, since the back side was used by the LGA/BGA lands.

The FPGA is at the north side slightly west of center with the flash to the east, then the STM32 is in the southwest corner with the oscillator and power supply components to the southeast.

[![Layout of SoM at the top layer](/assets/l431-som-layout.png)](/assets/l431-som-layout.png)

Layer 2 is all ground except for via antipads and a handful of very short (sub mm) fanout traces around the STM32.

Layer 3 is quite split up, containing islands of ground, 3.3V always-on power, 3.3V switched power, 2.5V power, 1.8V power, and 1.2V power as well as a bunch of fanout traces around the STM32.

[![Layout of SoM on layer 3](/assets/l431-som-layout2.png)](/assets/l431-som-layout2.png)

Layer 4 is just the back side mounting lands, so nothing exciting there.

## Building it

The board was made at JLC on their HDI process with 0.8mm overall thickness, using generic Tg170 dielectric and no specific stackup specifications (everything on the board is relatively low slew rate and the trace lengths from WLCSP bump to bottom side land are about 6 mm at most, so they should be electrically short). Vias were all filled and plated, including both buried vias in the L2-L3 core and blind microvias from L1-L2 and L3-L4.

The first challenge was figuring out how to handle the board to paste and assemble it. Normally a board this size would be on a large panel with rails and many other boards, but I was concerned about stresses from depanelizing with components this close to the margin (I don't have a fancy fiber laser or something to do low-force depanelization) and didn't want to waste dozens of boards to populate one of them.

I also used type 5 SAC305 solder paste (ChipQuik SMD291SNL10T5) for better performance on the fine pitch BGAs. I think this was necessary to get good printing, but I did run into some issues which I'll talk about in a bit.

After a few other experiments, I ended up using weak double-sided tape to secure one board being assembled (plus several extra spacer boards around it) then hand aligning the stencil under a microscope, pasting it, and lifting off the stencil.

[![Improvised solder paste fixture](/assets/som-paste2.jpg)](/assets/som-paste2-800.jpg)

[![Module with solder paste on it before populating any components](/assets/som-paste.jpg)](/assets/som-paste-800.jpg)

(Apologies for the quality of some of these photos, I used this project to test out my new "proboscis" macro probe lens and some of the focus/exposure settings weren't perfectly dialed in.)

The actual assembly went pretty smoothly without any major problems - a lot of slow careful tweezering with thorough planning of ordering so I didn't accidentally block my access to a part I needed to install later in the process. It took me about three hours end to end, but that was mostly because every time I picked up a new WLCSP I had to stop and take a high-resolution microscope scan of the RDL and die layout before I put it on the board, because why not :P

And of course I can't tease you about high res photos without sharing them so here's the STM32...

[![STM32L431 RDL / top metal](/assets/stm32l431-rdl.jpg)](/assets/stm32l431-rdl-800.jpg)

... and the T20W80.

[![T20W80 RDL / top metal](/assets/t20w80-rdl.jpg)](/assets/t20w80-rdl-800.jpg)

The one snag I did run into was that the 0201 capacitors varied dramatically in size: the 4.7 uF "0201" capacitors (Murata GRM035R60E475ME01D) I used on some of the low voltage core rails were really more like 0202. Murata's datasheet specifies the nominal size for 0201s as 600 x 300 μm with a tolerance of +/- 90 μm on both dimensions, but I measured the actual components as 595 x 472 μm - nearly square and 82 μm outside the datasheet maximum size. By comparison, the 1 μF 0201s I used for general decoupling measured 598 x 333 μm, very close to nominal.

This resulted in clearances between adjacent decoupling caps around some of the power components being significantly smaller than intended, but nothing shorted.

[![Measuring two different 0201 capacitors](/assets/som-caps.jpg)](/assets/som-caps-800.jpg)

[![0201 capacitors around a WLCSP with very tight clearance](/assets/som-clearance.jpg)](/assets/som-clearance-800.jpg)

One of the nice things about the entire PCB being this tiny is that it was very easy to check alignment of the CSPs simply by tilting the PCB and looking from an angle to visually confirm every solder bump was in the paste and aligned to the pad.

[![Tilting the board to inspect CSP alignment](/assets/som-balls1.jpg)](/assets/som-balls1-800.jpg)

After final inspection of every chip, it was time to go in the oven.

[![Populated board before reflow](/assets/som-populated.jpg)](/assets/som-populated-800.jpg)

## Reflow, inspection, and carrier board

I ran the module through my usual reflow profile (ramp-to-spike in a convection toaster oven with about 30 seconds Tal) and let it cool.

On initial inspection, it looked good - everything was properly aligned with no shorts or obvious opens. I'm always a sucker for the shiny silicon of a backside polished WLCSP like the FPGA.

[![Fully soldered board](/assets/som-reflow1.jpg)](/assets/som-reflow1-800.jpg)

[![Different angle showing the shiny WLCSP FPGA](/assets/som-reflow2.jpg)](/assets/som-reflow2-800.jpg)

And I wasn't kidding about it fitting on a thumb nail.

[![The board on my thumb nail with room to spare](/assets/som-thumbnail.jpg)](/assets/som-thumbnail-800.jpg)

Unfortunately, looking at a lower angle it didn't seem so pretty. There was visible "graping" (solder particles still visible as individual spheres, like a bunch of grapes) in several of the joints, rather than full coalescence. This can happen when reflowing fine mesh solder paste in air due to oxidation and flux-induced surface corrosion of the solder particles since they have a high surface to volume ratio. In the future, I might run some tests with nitrogen purging the oven to see if that improves performance at all.

[![Low angle view of solder balls](/assets/ball-inspection1.jpg)](/assets/ball-inspection1-800.jpg)

[![Low angle view of solder balls](/assets/ball-inspection2.jpg)](/assets/ball-inspection2-800.jpg)

I decided not to do anything initially since the board was going to be going through a second reflow cycle anyway when I put it on the carrier board.

So I made up a carrier board with a couple of LEDs and PMOD connectors, a USB-C port for power, and an FTDI USB-serial adapter. I also included a Xilinx-pinout JTAG header for the FPGA as per my usual standard, and a 20 pin Cortex ETM trace/SWD/JTAG connector for the MCU. Should be fine, right?

Before running the carrier through the reflow cycle with the SoM on it, I squirted a bunch more flux on top of the module in hopes that this would improve the solder joint quality. As it turned out, it mostly did - I cleaned the board afterwards, defluxed it, and it definitely looked less grape-y.

[![Finished SoM on carrier board](/assets/som-carrier.jpg)](/assets/som-carrier-800.jpg)

## Bringup

MCU bringup was pretty uneventful, the STM32L431 is a part I've used a lot before and I use it as a supervisor / PMIC on most of my large designs already. I got it running, printing debug messages to a UART, toggling some LEDs, ramping up the other power rails, and happy in an hour or so.

The FPGA took a bit more time. I had to add a bit more code to the MCU to configure all of the strap pins, then fight with the Efinix software to recognize my Digilent HS2 JTAG dongle. After that, I was able to load a simple blinky bitstream and it worked. I thought I was done.

Then I tried to burn an image to the SPI flash. I got weird confusing errors talking about invalid versions and such, that implied the JTAG adapter wasn't able to talk to the SPI bridge bitstream (typically flash programming on FPGAs is implemented by loading a custom bitstream that interfaces to the hard JTAG block, reads data from it, then forwards it out to the SPI pins). Most interestingly, though, my blinky was still blinking away happily. It seemed like the JTAG load of the bridge had failed.

So I power cycled the board to see if something funny was going on, tried again, and everything was fine - the flash programmed without issue, I cycled the board again and the blinky booted from flash. Yet again, I thought I was done... Until I tried to load a different test firmware via JTAG and *that* failed. As did loading a new bitstream to the flash. Basically I was stuck running the blinky with no way to get out of it. Now that the flash had a valid bitstream, power cycling was no longer sufficient to reset things to a blank state!

Eventually I concluded that the FPGA wasn't able to be JTAG programmed with a new bitstream unless it was in a clean reset state, i.e. no other bitstream already running. Luckily most of the strap pins on the FPGA were connected to the MCU, because I was trying to optimize for area. Rather than having pullup / down resistors on the straps, my plan was to drive them from the MCU during the FPGA boot process, then after the FPGA was loaded repurpose those same pins as a SPI bus between the FPGA and MCU allowing them to talk to each othe. And of course I already had access to `CDONE` and `CRESET_N` because the same MCU was also acting as a PMIC/reset controller.

The FPGA has five strap pins: `TEST_N` (test enable), `SS_N` (SPI flash chip select), and `CBUS[2:0]` (mode pins). `SS_N` was pulled high with a resistor to deselect the SPI flash during early boot (which also puts the FPGA into SPI active/master mode), while the rest of the pins were driven by the MCU.

Xilinx FPGAs have only one strap mode for "boot from SPI flash"; they read the bitstream header in x1 mode then look for a flag instructing them to switch to quad mode for loading the bulk of the image or not. Trion, on the other hand, relies on strap modes for selecting single, dual, or quad SPI. I realized that I could take advantage of the fact that I had not pinned the flash out in quad mode, and set `CBUS` to `3'b101` (x4) in the MCU firmware instead of `3'b111` (x1). This caused the FPGA boot from flash to fail, at which point I could then JTAG it successfully (once); I still had to either power cycle the board or soft reset it from the MCU before configuring it a second time.

I went back to read AN006, the Efinix appnote on configuring Trion FPGAs, and saw something I had missed: for a specific handful of smaller devices (which turned out to match exactly to the various fusings and bondouts of the `Q8` and `Q20` dies) you're supposed to connect `CRESET_N` and `SS_N` to the debugger.

Reading between the lines a bit (Efinix seems to be hesitant to publish errata for silicon bugs) it seems like the `Q8` / `Q20` Trion dies have a bug in the JTAG programming flow that prevents them from properly resetting the configuration if a design is already loaded. The official workaround is to basically do what I did, but in a slightly different way: strapping `SS_N` low then resetting it, causing it to come up in SPI passive mode waiting for a SPI bitstream that is never going to come - but more importantly, not booting from flash. Once this is done then you can JTAG it like normal.

It seems like the larger (newer)? Trion devices as well as Titanium don't have this bug, but just to be safe I will probably drive all of the mode straps from the supervisor MCU on my next couple of boards. I don't have whatever JTAG dongle they expect you to use (I see some references to a FT2232 mini module) so I'm just going to keep using the HS2 plus using the supervisor to reset the FPGA on any future designs using Q8/Q20. It works.

## Final thoughts

Who knows if I'll actually use this module for anything real... it's limited on IO, the FPGA-MCU interface is pretty low bandwidth, and it's quite a bit of work to actually stuff more of them. But it gave me the opportunity to learn more about designing boards for Efinix parts and flex my tiny-PCB-assembly muscles which was a lot of fun.

Like this post? [Drop me a comment on Mastodon](https://ioc.exchange/@azonenberg/117804342818961439)
