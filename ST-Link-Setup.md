> [!IMPORTANT] 
> If you are looking for **_BlueSCSI v2_** documentation please go here: https://github.com/BlueSCSI/BlueSCSI-v2/wiki

## STLinkV2 Setup

STLink's are device programmers needed to load the USB Bootloader or for development and debugging. If your BlueSCSI has USB capability you do not need this.

Be sure to buy the "Clone" STLink V2 programmer - the official STLink programmer does not work.

![160190399-a3275132-822e-42ad-894b-af20bde0e57f](https://user-images.githubusercontent.com/271734/164898258-486fe205-61c5-46ff-8f4a-fc5a6342da8e.png)

Make sure the STLinkV2 is up to date - Latest Firmware

Connect pins `SWDIO`, `GND`, `SWCLK`, and `3.3v` from the programmer to the Blue Pill.

**NOTE:** These are not the same as Serial ports.
