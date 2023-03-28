The bootloader of a Hydrasynth Desktop machine has been dumped from its internal flash using an official tool by ASM, which they no longer distribute: "HydrasynthUpdaterForDevelopment.exe" (9f0a47d734c765a96c217177fd9857d1a2ab057e5dd958f3d15358078214a428).

According to decompiled bootloader code, the Hydrasynth Desktop can be booted into six different partitions of its internal flash memory.
The bootloader determines which flash partition should be booted into by reading a byte from memory address 0xFA000004. This byte is then AND'ed with bitmasks in order to find out about which button combinations are held.

```
(*(BYTE *)0xFA000004 & 0x50) == 0x50 -> boot A5 Bootloader
(*(BYTE *)0xFA000004 & 0x60) == 0x60 -> boot A5 Selfcheck
(*(BYTE *)0xFA000004 & 0x30) == 0x30 -> boot A5 Reserve1
(*(BYTE *)0xFA000004 & 0x0c) == 0x0c -> boot A5 Reserve2
(*(BYTE *)0xFA000004 & 0x14) == 0x14 -> boot A5 Reserve3
otherwise                            -> boot A5 Code
```

In reference to the user manual, holding the two buttons ARP ON & Latch when the machine is turned on causes the bootloader to boot into firmware update mode.
