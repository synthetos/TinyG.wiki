**Affordable Industrial Grade Motion Control**

Welcome to the TinyG wiki!

<div da
<noscript>Don't have a TinyG?  <a href="https://synthetos.myshopify.com/cart/341591135:1" target="_blank">Buy a TinyG now.</a></noscript>
<p>
<br>
This wiki is the TinyG user manual and programmer's guide. We (Synthetos) maintain it, but it's an open wiki. If you want to post wiki-type stuff, feel free to do it here. Please let us know via a github Issue if it's anything major. Github Issues are good for requested changes, discussions and bona-fide software bugs.

The wiki has info for the current version of TinyG, which is the v8 hardware and firmware version 0.97. It also has docs for previous versions.
![Version 8 of the TinyG board](http://farm4.staticflickr.com/3719/12692585715_ca174304c0_b.jpg)

For general support use the [Synthetos Forums](https://www.synthetos.com/forum/tinyg/)
The forum is for general questions about how to setup and use tinyg (and gShield). Sometimes the questions end up in the github issues list, but generally they do not. Feel free to post github issues as you see fit, but more people read the forum than the issues, so if you are looking for help the forum is probably a better choice.

There is also a [TinyG Development Google Group](https://groups.google.com/forum/?hl=en&fromgroups#!forum/devTinyG). This is a conversation about new development, options, related products like controllers and android tablets, etc.

Please come visit / join any or all of the above.

### edge-next: the 2026 update
[![TinyG edge-next, 2026 update](images/tinyg-edge-next-2026.png)](https://github.com/synthetos/TinyG/tree/edge-next)

`edge-next` (firmware build 450) is the next TinyG firmware: more than a hundred fixes to motion planning, feedhold, homing, probing, G-code parsing, serial input and flow control, and settings storage, most of them tested on real TinyG v8 boards. It is experimental: read the warnings in the [edge-next readme](https://github.com/synthetos/TinyG/tree/edge-next) before flashing, and use `master` for production.

### Getting Started and Basic Setup
* [What is TinyG?](What-is-TinyG) -  A hardware and software description
* [TinyG Start Page](TinyG-Start)
* [Connecting TinyG](Connecting-TinyG)
* [Configuring TinyG](TinyG-Configuration)
* [Sending Gcode Files](TinyG-Sending-Files)
* [Troubleshooting](Troubleshooting)

### More Setup, Tuning, and Specialized Uses
* [More Setup Info](Initial-Setup)
* [TinyG Tuning](TinyG-Tuning)
* [Homing and Limit Switch setup](Homing-and-Limits-Description-and-Operation) and [Troubleshooting Homing](Homing-and-Limits-Setup-and-Troubleshooting)
* [Updating Firmware](https://github.com/synthetos/TinyG/wiki/TinyG-Updating-Firmware)
* [Firmware Download Page](http://synthetos.github.io/)

### Discussion Topics and Reference Pages
* [Gcode Supported by TinyG](Gcode-Support)
* [Command Line Operation](TinyG-Command-Line)
* [JSON Operation](JSON-Operation) and [JSON Details](JSON-Details)
* [Status Reports](Status-Reports)
* [Status Codes](TinyG-Status-Codes)
* [Units Modes - Inches and Millimeters](Inch-and-Millimeter-Units-Mode)
* [Feedhold and Cycle Start (Pause and Resume)](TinyG-Feedhold-and-Resume)
* [Shapeoko Notes](TinyG-Shapeoko-Notes) and [Example Shapeoko Setup](TinyG-Shapeoko-Setup)
* [Using TinyG with External Stepper Drivers](TinyG-Using-External-Drivers)
* [TinyG Data Sheets](https://github.com/synthetos/TinyG/wiki/Data-Sheets)
* [Hardware and Mechanical](TinyG-Hardware-Information)
* [Licensing](TinyG-Licensing)

### Resources
* [TinyG Projects](TinyG-Projects) List your project here!
* [Stepper Motors and Power Supplies](Stepper-Motors-and-Power-Supplies)

### Developer Pages
* [Introduction to the TinyG Code Base](Introduction-to-the-TinyG-Code-Base)
* [Tool Chains and Project Setup](Tool-Chains-and-Project-Setup)
* [State Model](TinyG-State-Model)
* [Flow Control and Footers](Flow-Control-and-Footers)
* [Developer Notes](TinyG-Developer-Notes)
* [Additional Notes](Additional-Notes)
* [Boot Loader](TinyG-Boot-Loader)
