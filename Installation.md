## Installation and Configuration

 1. Download the pre-compiled `.img` file from the Github `Releases` section (located to the right of this README on this page). 
 2. Write the `.img` file to your bootable media (USB Stick, portable hard drive, etc.). See the [Bootable Media Creation Resources Per OS](#bootable-media-creation-resources-per-os) section for links to resources for the OS that you'll be attempting to flash *from*.
 3. Shutdown your system and reboot into MoneroOS using your removable media.
    - ***Note:*** While the exact instructions vary from system to system, this is generally done by pressing either _F8, F9, F10,_ or _F11_ directly after you power on your system. If none of these work, use your preferred search engine to find out how to boot from USB on your specific system.  
 5. Create a new XMRig configuration file using the <a href="https://xmrig.com/wizard">Configuration Wizard</a> or use your existing configuration file, copying either into the mounted partition labeled `COWMOS`. Note that this configuration file must be named `config.json`. 

### Bootable Media Creation Resources Per OS

While full step-by-step instructions to create bootable media out of the MoneroOS `.img` file are outside of the scope of this README at this time, resources are linked below for your convenience. Once you have chosen a given method or program for the OS you'll be writing MoneroOS *from*, either follow the documentation they provide, or use your preferred search engine to search for more detailed instructions.  

 - Linux: <a href="https://wiki.archlinux.org/title/USB_flash_installation_medium#Using_basic_command_line_utilities">USB flash installation medium (ArchWiki)</a>, <a href="https://unetbootin.github.io/">UNetbootin</a>, <a href="https://github.com/mbusb/multibootusb">multibootusb</a>, <a href="https://etcher.balena.io/">balenaEtcher (recommended for beginners)</a>
 - Windows: <a href="https://unetbootin.github.io/">UNetbootin</a>, <a href="https://rufus.ie/en/">Rufus</a>, <a href="https://github.com/mbusb/multibootusb">multibootusb</a>, <a href="https://etcher.balena.io/">balenaEtcher (recommended for beginners)</a>
 - Mac: <a href="https://unetbootin.github.io/">UNetbootin</a>, <a href="https://etcher.balena.io/">balenaEtcher</a>
   - ***Note:*** While it may be possible to create bootable media using a Mac with the M1 or M2 chip, MoneroOS will ***not*** be able to run on systems with either of these chips due to architecture limitations. 