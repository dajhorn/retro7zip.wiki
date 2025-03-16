# UnRAR

The `7za.exe` program variant includes the [UnRAR](https://www.rarlab.com/rar_add.htm) component, which means that it has compatibility similar to 32-bit builds of WinRAR, which means that it can unpack RAR files that:

- Were made by RAR version 1 through WinRAR version 6.
- Are in the "RAR1", "RAR2", "RAR4", or "RAR5" container format.
- And have a maximum dictionary size of 1 gigabyte.


# Notes for making RAR archives for the DOS platform


## Summary 

- RAR 2.90 should be used to create archives for 16-bit DOS machines.
- RAR 3.93 should be used to create archives for 32-bit DOS machines.
- WinRAR 2.90 provides the smallest SFX module for 16-bit DOS machines.

Versions after 3.93 create DOS-compatible archives with insignificantly better efficiency, and occasionally introduce compatibility quirks for DOS machines.


## RAR 2.50

https://www.rarlab.com/rar/rar250.exe

- `rar a -m5 -mm -s` is the best invocation.
- Is the last native implementation for 16-bit DOS hosts.
- Reads archives at the “RAR2” level with a maximum dictionary size of 1024KB.
- Writes archives at the “RAR2” level with a maximum dictionary size of 64KB.
- The bundled IDOS.SFX module has a 64KB dictionary limit.


## RAR 2.90 

https://www.rarlab.com/rar/rarx290.exe

- `rar32 a -m5 -mdE -mm -s` is the best invocation.
- Last of the version 2 release series.
- Reads archives at the “RAR4” level with a maximum dictionary size of 4096KB.
- Writes archives at the “RAR2” level with a maximum dictionary size of 1024KB.
- Has the recovery record feature, but lacks the recovery volume feature.
- Warns “the file header is corrupt” for some directory records in archives created by WinRAR versions 4, 5, or 6.


## RAR 3.93

https://www.rarlab.com/rar/rarx393.exe

- `rar32 a -m5 -mdG -s` is the best invocation.
- Last of the version 3 release series.
- Last native implementation for 32-bit DOS hosts.
- Last version that sets the DOS platform indicator in archives.
- Last version that creates archive headers recognized by RAR 2.50.
- Has the recovery record feature and the recovery volume feature.


## WinRAR 2.90

https://www.rarlab.com/rar/wrar290.exe

- Runs on Windows 11.
- Bundles the smallest SFX module for 16-bit DOS.
- The `DOS.SFX` file from WinRAR 2.90 is 9,493 bytes and has a 64 KiB dictionary limit.
- Copy `DOS.SFX` to a RAR 2.90 installation path and rename it `DEFAULT.SFX`.

For comparison, the redistributable `PK250DOS.EXE` bundles a `PKUNZJR.COM` utility that is 2,916 bytes and can be used as an SFX module for ZIP archives.


## WinRAR 6.24

https://www.rarlab.com/rar/winrar-x32-624.exe

https://www.rarlab.com/rar/winrar-x64-624.exe

- `rar a -m5 -ma4 -mdG -s` is the best invocation.
- Last of the version 6 release series.
- Last version with a 32-bit build.
- Last version that can create archives at the “RAR4” level.
- RAR 3.93 reads "RAR4" archives created by this version.
- RAR 3.93 is only slightly less efficient than this version at the "RAR4" level.


## Efficiency Comparisons

- RAR 6.24 is typically less than 5% more efficient than RAR 2.50 with a 64 KiB dictionary.
- RAR 6.24 is typically less than 2% more efficient than RAR 3.93 with a 64 KiB dictionary.
- RAR 6.24 is typically less than 1% more efficient than RAR 3.93 with a 4096 KiB dictionary.

# Compatibility Tables

## Old RAR4 Container Family

<table><tbody>
  <tr>
    <td align="right">Readers</td>
    <td align="center" colspan="6">Writers</td>
  </tr>
  <tr>
    <td></td>
    <td>RAR 1.55</td>
    <td>RAR 2.90</td>
    <td>WinRAR 3.90</td>
    <td>WinRAR 4.20</td>
    <td>WinRAR 5.91</td>
    <td>WinRAR 6.24</td>
  </tr>
  <tr>
    <td></td>
    <td align="center">RAR1</td>
    <td align="center">RAR2</td>
    <td align="center" colspan="5">RAR4 Container Family</td>
  </tr>
  <tr>
    <td align="right">7za.exe</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
  </tr>
  <tr>
    <td align="right">RAR 1.55</td>
    <td align="center">✅</td>
    <td align="center">❌<sup>1,2</sup></td>
    <td align="center">❌<sup>1,2</sup></td>
    <td align="center">❌<sup>1,2</sup></td>
    <td align="center">❌<sup>1,2</sup></td>
    <td align="center">❌<sup>1,2</sup></td>
  </tr>
  <tr>
    <td align="right">RAR 2.50</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">❌<sup>1</sup></td>
    <td align="center">❌<sup>1,2</sup></td>
    <td align="center">❌<sup>1,2</sup></td>
    <td align="center">❌<sup>1,2</sup></td>
  </tr>
  <tr>
    <td align="right">WinRAR 2.50</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">❌<sup>1</sup>❗</td>
    <td align="center">❌<sup>1</sup>❗</td>
    <td align="center">❌<sup>1</sup>❗</td>
    <td align="center">❌<sup>1</sup>❗</td>
  </tr>
  <tr>
    <td align="right">RAR 2.90</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">❌<sup>2</sup></td>
    <td align="center">❌<sup>2</sup></td>
    <td align="center">❌<sup>2</sup></td>
  </tr>
  <tr>
    <td align="right">WinRAR 2.90</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">❌<sup>1</sup>❗</td>
    <td align="center">❌<sup>1</sup>❗</td>
    <td align="center">❌<sup>1</sup>❗</td>
  </tr>
  <tr>
    <td align="right">RAR 3.93</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
  </tr>
  <tr>
    <td align="right">WinRAR 3.93</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
  </tr>
  <tr>
    <td align="right">WinRAR 4.20</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
  </tr>
  <tr>
    <td align="right">WinRAR 5.91</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
  </tr>
  <tr>
    <td align="right">WinRAR 6.24</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
  </tr>
  <tr>
    <td align="right">WinRAR 7.11</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
    <td align="center">✅</td>
  </tr>
</tbody></table>

- ❌<sup>1</sup> Unrecognized Methods
- ❌<sup>2</sup> Unrecognized Headers
- ❗ Crashes

### Testing Notes

Archives were created with maximal compression and maximum dictionary sizes:

- RAR 1: `rar a -m5 -s`
- RAR 2:  `rar a -m5 -mdE -mm -s`
- WinRAR 3 and WinRAR 4:  `rar a -m5 -mdG -s`
- WinRAR 5 and WinRAR 6:  `rar a -m5 -ma4 -mdG -s`
- WinRAR 7 cannot create archives in the old RAR4 container format.

