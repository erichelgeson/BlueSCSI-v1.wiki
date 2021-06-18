# Macintosh 

## Working without issue

SE/30, Classic, Classic II, Mac IIci, Color Classic, LC I/II/III, LC 475, LC 575, 6100

## Working with caveats

### Plus

The Plus does not provide TERM POWER. It must be powered via the berg connector or USB on the BluePill.  You can alternatively [modify your logic board by adding a diode](https://retroguy.blog/2020/01/14/booting-a-mac-plus-out-of-an-external-scsi2sd-card/) which will allow the SCSI connector to provide termination power

You must also have a 1.0-c or above. A 1.0-b can be bodged to a 1.0-c.

Currently all ROM versions work - but only System 7 will run on it. System 6 will freeze at boot.

### SE

Some users have reported that SE's have an incompatible SCSI chipset. Some NCR chipsets may not work.

### IIsi

The IIsi does not provide TERM POWER. It must be powered via the berg connector or USB on the BluePill.

From the IIsi service manual:
"The 85C80 [SCSI controller] does not provide the internal SCSI disk drive with termination power; the drive provides the termination power.”

### PowerMacs

Be sure to use the shortest cable possible and check voltage of your TERMPOWER.

For example on the 6100's cable the HDD is usually plugged into the last location. This will be too long of a run for termination to work properly so you will have to place it mid-chain. We are exploring (and there are variants) with active termination which should handle longer cable runs.

# Amiga

Currently none of the core developers have Amiga machines to test with so these are reported by the community.

## Working

## Not working 

* Amiga 2500UX with an A2091 SCSI card - Sees drive, but throws error.