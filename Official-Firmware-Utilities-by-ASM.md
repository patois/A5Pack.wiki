With the release of firmware version 2.0, ASM released new firmware update utilities along with the firmware images.
Before ASM decided to remove it again, the Windows version of their firmware update packs happened to contain a development version of the firmware utility that came with additional features. Beyond the common firmware flashing functionality, the development version is able to unpack and re-pack Hydrasynth firmware images, as well as dump flash sections from the Hydrasynth hardware.

Among others, the flash dumping feature can be used to dump flash sections that usually do not come with official firmware updates, such as the Hydrasynth bootloader or its "A5 Voice" section, which is believed to contain the synthesizer's wavetables. It is probably a good idea to back up any of the sections before flashing any of it.

The file name of the development version of the official ASM firmware updater is `"HydrasynthUpdaterForDevelopment.exe"` with the following SHA256 hash: 

`9f0a47d734c765a96c217177fd9857d1a2ab057e5dd958f3d15358078214a428`

Official firmware update packages by ASM that had the development version of the firmware update utility are as follows:

```
Hydrasynth_Deluxe_Firmware_Pack_2.0.0 00b8c2de519f33448c9987b639495fbecdad4f46de711df9220e5145c98a9a29
Hydrasynth_Explorer_Firmware_Pack_2.0.0.zip 1cb90312be687511eb1d3304192efc77f78804a325b08208b1dc143399a48238
Hydrasynth_Keyboard_Firmware_Pack_2.0.0.zip 216d8ac350866235cded3aa7d65ef75779fd2eff7bde0992b1e1bfce41fe5913
Hydrasynth_Desktop_Firmware_Pack_2.0.0.zip 5339b6449bc4077d21d014943742594088ecd32adafa275da39b534e53601fb1
```