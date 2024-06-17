> [!IMPORTANT] 
> If you are looking for **_BlueSCSI v2_** documentation please go here: https://github.com/BlueSCSI/BlueSCSI-v2/wiki

1.1 DB25 Assembly - Work In Progress

# Before you start

**Read through all instructions before starting.**

**Read through all instructions before starting.**

Verify you have all the components
* Preprogrammed STM32 BluePill with 2x 20 pin headers
* BlueSCSI 1.1 DB25 PCB
* PCB Mount DB25 connector
* 1x [Diode](https://www.mouser.com/ProductDetail/583-1N5818-T)
* 2x [220ohm Resistor Networks](https://www.mouser.com/ProductDetail/652-4610X-1LF-220)
* 2x [330ohm Resistor Networks](https://www.mouser.com/ProductDetail/652-4610X-1LF-330)
* [MicroSD Socket](https://www.mouser.com/ProductDetail/538-104031-0811)
* (Optional) - 3d printed Case

# Assembly videos

[Branchus Creations - Building and setting up an external DB25 BlueSCSI (22:59)](https://www.youtube.com/watch?v=sbqkIQz7n78)

# Building

1. Solder the surface mount SD Card holder onto the bottom of the board. Use the [Drag Solder](https://www.youtube.com/watch?v=Z_KL4fWOMug) technique
   * Once on, check continuity of all connections. Fixing this after the BluePill is on will be difficult.
   * Ensure the SD card fits and you dont have too much solder on the sides or contacts - if you do, you can use solder wick to clean some off

![SD slot placement](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_1-SDslot_web.jpg)

![SD slot soldered](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_2-SDSlot_web.jpg)

2. Solder the diode to the bottom of the board. Take note of the orientation and ensure it is as flush with the PCB as possible.  Trim the excess legs when finished.

![Aligning the diode](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_3-Diode_web.jpg)

![Trim the diodes pins](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_4-Diode_web.jpg)

3. Solder on the resistor nets, take note of the orientation, and the location of the 220's and 330's. Use the guide below for help.
The dot on the resistor net should be on the left, signifying the first pin. The dot and text on the resistor net should be facing toward where the BluePill will be installed.

* Note: The resistor net components may have a _slightly_ different number printed on them. For example, the 300 ohm resistor net may have 331 printed on it and the 220 ohm resistor net may have 221 printed on the part.

![image](https://user-images.githubusercontent.com/79212210/175832519-52d023af-8483-464f-911b-c1577de62948.png)

_Note:_ Some assemblers have preferred to solder the BluePill's yellow headers onto the board before soldering on the resistor nets. This may reduce the chance of installing the resistor nets in a way where they would block the installation of the BluePill later on.
![Bluepill header pins](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_5-BluepillPins_web.jpg)
![Resistor nets installed](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_6_Rnets_web.jpg)

4. Solder on the BluePill
   * If you are putting this in a case and don't want to trim the extra length of the two 20 pin headers, you can put the long side of the headers up.  But it's recommended you put the long side down and trim the extra legs
   * Ensure the orientation of the BluePill.  The USB port will be above the SD slot.  
   * Once you solder on the headers on the bottom of the board, ensure they're not shorting out with the SD slot.
   * _Recommended:_ Cut the header legs sticking out of the bottom of the BlueSCSI so it will fit in a case.

![Add the BluePill](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_8-BluePillAdded_web.jpg)

5. Solder on the DB25 connection

![Add the DB25 Port](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_9-DB25port_web.jpg)

6. Inspect your work
   * Double check for shorted/bridged pins, spots missing solder, etc.
7. Put it in the 3d printed case 

![Add the case](https://mac84.net/web/wp-content/uploads/bluescsi-db25/BlueSCSIDB25_10-Case-web.jpg)

8. [Configure it](https://github.com/erichelgeson/BlueSCSI/wiki/Usage)
9. Test it!
   * Plug it into your favorite Mac, run a benchmark with SCSI Director Pro, play some Lemmings, write a document in ClarisWorks, enjoy!

## Built
![](https://tom.scsi.blue/wp-content/uploads/2021/12/DB25-Built.jpg)