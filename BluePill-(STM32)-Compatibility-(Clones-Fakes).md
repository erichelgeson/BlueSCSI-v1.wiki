> [!IMPORTANT] 
> If you are looking for **_BlueSCSI v2_** documentation please go here: https://github.com/BlueSCSI/BlueSCSI-v2/wiki

BlueSCSI has worked with ALL (yes all) Clones, Fakes, etc of the STM32F103C chip.

### Clones

This includes clones such as:

* CH32F103C
* CKS32F103C
* APM32F103C - Requires clock to be set at 96MHz

In fact they can be slightly faster.

### Fakes

"Fake" (labeled STM32F103C but are not from STM (almost all on the market) work just fine as well.

There is only one known issue with [SanDisk and the WCH STM32 fakes](https://github.com/erichelgeson/BlueSCSI/wiki/SD-Cards#sandisk-and-stm32-clones).

You should buy them from a location where you can return easily (if for some reason the build quality is poor) or buy one that has been tested by us at https://scsi.blue/

Tested and Good Chip Markings:
```
CH32F103 / C8T6 / 401532A25
STM32F / 103C8T6 / 9902Q 93 / MYS 928
STM32 / F103C8T6 / 99053 9U / MYS 630
STM32F / 103C8T6 / 99 [missing]
STM32 / F103C8T6 / GQ2OP 1C93 / CHN GQ 744
STM32 / F103C8T6 / 9906G 98 / MYS 526
STM32 / 103C8T6 / CQ21R1190 / CHN GQ 036
STM32F / 103C8T6 / 9902Q 93 / MYS 928
STM32 / F10318T6 / 991KA 93 / MYS 803
STM32F / 103C8T6 / 990N7 93/ MYS 004
```