By default the BlueSCSI is detected as a `QUANTUM BLUESCSI F1 1.0` - which is great for Vintage Mac computers.

If you wish to override this you can place a text file on the root of the SD Card named `scsi-config.txt` with three lines each ending with a new line:

* The first line is the vendor and must be exactly 8 characters. (add spaces if not)
* The second line is the product and must be exactly 16 characters. (add spaces if not)
* The third line is the version and must be exactly 4 characters. (add spaces if not)

Example (`·` == `blank space`):
```
SEAGATE··
ST410800N·······
1.0·

```