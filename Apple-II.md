
FlashFloppy features an alternative firmware emulating an Apple II
drive.

### SFRKC30.AT2 (QFN32) Goteks

Special attention is needed for Gotek model SFRKC30.AT2, which uses a
small QFN32 MCU, because the rotary-select pin at the [KC30
header][kc30] is reassigned to the Apple II disk interface.

* If using a rotary encoder the switch wire, marked SW
on the [KC30 diagram][kc30], must be moved to the rearmost pin,
closest to the floppy connector, of jumper position JA. All other
rotary encoder wires should remain at the KC30 header.

* You must use an alternative version of the update bootloader which
knows that the rotary-select pin is reassigned, to avoid spuriously
entering firmware-update mode at power on.
The alternative bootloader is supplied in
both DFU and HEX formats in the `alt/apple2/at2-bootloader` folder of
the FlashFloppy distribution. You should [program][program] this
bootloader before applying the Apple2 update file for the main
firmware as instructed below.

### Programming the Apple II Firmware

Follow steps for [Firmware Update](Firmware-Update) but use the update
file contained in the **alt/apple2** subfolder of the FlashFloppy
distribution.

### Jumper Configuration

The Apple II firmware requires a jumper at location **S0** only.

### Connecting to the Apple II Disk Controller

| IDC20 | DB19 | Signal Name    | Gotek Pin  |
|-------|------|----------------|---------|
|   2   | 11   | PH0            | UART RX (J4) |
|   4   | 12   | PH1            | UART TX |
|   6   | 13   | PH2            |   18    |
|   8   | 14   | PH3            |   20    |
|  10   | 15   | /WREQ          |   24    |
|  12   | 16   | SEL            |   32    |
|  14   | 17   | /DRVEN         |   10    |
|  16   | 18   | RD             |   30    |
|  18   | 19   | WR             |   22    |
|  20   | 10   | WRPROT         |   28    |
|  11   |  6   | +5v (Power)    |  +5v    |
|  1,3,5,7 | 1,2,3 | Ground (GND) |  GND  |

Notes:
* **IDC20:** Pins at the Apple II IDC 20-pin header
* **DB19:** Pins at the Apple II D-sub 19-pin connector
* **Developers only:** In a serial debug build of the firmware,
  signals PH0 and PH1 are moved respectively to
  [KC30 rotary header][kc30] pins DT (J8) and CLK

### Using the Apple II Firmware

Usage is straightforward and very similar to the regular firmware.
Apple II firmware currently supports only HFE images (**.HFE** file extension)

You can convert PO and DO files to HFE using the Greaseweazle
command-line tool. For example:
```
gw convert mydisk.po mydisk_po.hfe::double_step
```

To convert a modified HFE image back to PO/DO:
```
gw convert mydisk_po.hfe mydisk.po
```

### Apple2 Mode

The multi firmware, in alt/multi/ of a release, serves an Apple2
host, an Agat or a Pravetz with a Disk II controller among them, and a
Shugart host as well: it watches the four stepper phase inputs for
200 ms at boot and switches to Apple2 mode when an Apple2 controller
drives them, else it works as the shugart firmware does. In Apple2
mode it serves 140K disks from HFE, .nib, .nic, .dsk, .do and .po
images. The shugart firmware has no Apple2 mode, and the apple2
firmware, in alt/apple2/, has that mode alone, with HFE images only.

Detected automatically:
- The host, at boot: Apple2 when at least three of the four phase
  inputs are low for a quarter of the window, Shugart otherwise.
- The wiring of Oleg Odintsov's Gotek firmware 307 for the Agat, with
  phase 1 on pin 32 of the floppy connector, as well as the standard
  one; not in the debug build for the STM32F105 and AT32F415.
- The sector order of a .dsk: ProDOS order if a ProDOS volume
  directory starts in block 2 where ProDOS order puts it, DOS 3.3
  order otherwise. A .do is always in DOS 3.3 order and a .po in
  ProDOS order, so renaming the file overrides a wrong guess.
- The 128-byte trailer that names the disk at the end of some Agat
  .dsk images, which is left as it is.
- Images that cannot be Apple2 disks, by their size alone: an HFE over
  1.25 MB and a sector image of other than 35 to 40 tracks are left
  out of the list, so 840K Agat disks do not show in Apple2 mode.
- An HFE whose header names an encoding that does not suit the mode,
  GCR in Shugart mode or any other in Apple2 mode, is refused.

Deliberately left out, as rare, or because the guess would be made
from the disk's contents with no way to override it:
- An HFE whose header leaves the encoding unknown, as Greaseweazle
  writes Apple2 images, is served in either mode; the logfile build
  notes when its first track looks like the other encoding. Telling
  the encoding from the data would misjudge damaged disks.
- A 160K PC image named .dsk is listed in Apple2 mode and served as
  noise.
- A sector image keeps no volume number: its sectors carry 254, the
  one DOS 3.3 formats with, and software that wants another fails.
- A sector image holds standard 16-sector tracks only. Half tracks,
  nonstandard sectors and other copy protection need .nib, .nic or
  HFE; a write to a sector image that is not a standard data field is
  dropped, with a "Bad CRC" line in the log.
- DOS 3.2's 13-sector disks are not supported.
- In Shugart mode .dsk keeps its usual meaning.

[kc30]: Hardware-Mods#kc30-rotary-header
[program]: Firmware-Programming