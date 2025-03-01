# UnRAR

The `7za.exe` program variant includes the upstream UnRAR code, which means that it has compatibility similar to 32-bit builds of WinRAR, which means that it can unpack RAR files that:

- Were made by RAR version 1 through WinRAR version 6.
- Are in the "RAR1", "RAR2", "RAR4", or "RAR5" container format.
- With a maximum dictionary size of 1 gigabyte.


# Notes for making RAR archives for the DOS platform


## Summary 

- RAR 2.90 should be used to create archives for 16-bit DOS machines.
- RAR 3.93 should be used to create archives for 32-bit DOS machines.
- Subsequent RAR versions create DOS-compatible archives with insignificantly better efficiency and occasional compatibility quirks.


## RAR 2.50

`rar a -m5 -mm -s`

- Is the last native 16-bit implementation for DOS hosts.
- Writes archives at the “RAR2” level with a maximum dictionary size of 64KB.
- Reads archives at the “RAR2” level with a maximum dictionary size of 1024KB.
- The bundled IDOS.SFX module has a 64KB dictionary limit.


## RAR 2.90 

`rar32 a -m5 -mdE -mm -s`

- Last of the version 2 release series.
- Reads archives at the “RAR4” level.
- Writes archives at the “RAR2” level.
- Has the recovery record feature, but lacks the recovery volume feature.
- Warns “the file header is corrupt” for some directory records in archives created by WinRAR versions 4, 5, 6.


## RAR 3.93

`rar32 a -m5 -mdG -s`

- Last of the version 3 release series.
- Last native 32-bit implementation for DOS hosts.
- Last version that sets the DOS platform indicator in archives.
- Last version that creates archive headers recognized by RAR 2.50.
- Has the recovery record feature and the recovery volume feature.


## WinRAR 6.24

`rar a -m5 -ma4 -mdG -s`

- Last of the version 6 release series.
- Last version with a 32-bit build.
- Last version that can create archives at the “RAR4” level.
- RAR 3.93 reads "RAR4" archives created by this version.
- RAR 3.93 is only slightly less efficient than this version.


## Efficiency Comparisons

- RAR 6.24 is typically less than 5% more efficient than RAR 2.50 with a 64KB dictionary.
- RAR 6.24 is typically less than 2% more efficient than RAR 3.93 with a 64KB dictionary.
- RAR 6.24 is typically less than 1% more efficient than RAR 3.93 with a 4096KB dictionary.