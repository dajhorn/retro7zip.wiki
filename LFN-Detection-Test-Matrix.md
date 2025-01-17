## Long File Names: Compatibility of Detection Methods

<table>
<tr> <td align="center" colspan="2">LFN Host</td>             <td align="center" colspan="4">LFN Detection Method</td></tr>
<tr> <td>Distribution</td>             <td>LFN Provider</td>  <td align="center"><b>I21h F71h</b></td><td align="center"><b>I2Fh F16h</b></td><td align="center"><b>I71h FA0h Null</b></td><td align="center"><b align="center">I71h FA0h CWD</b></td></tr>

<tr> <td>DOSBox-X</td>                 <td>Forced Off</td>    <td align="center"><tt>❌(+)</tt></td> <td align="center"></td> <td align="center">✅</td> <td align="center">✅</td> </tr>
<tr> <td>DOSBox-X</td>                 <td>Forced On</td>     <td align="center">✅</td> <td align="center"></td> <td align="center">✅</td> <td align="center">✅</td> </tr>

<tr> <td>FreeDOS 1.4</td>              <td>None</td>          <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> </tr>
<tr> <td>FreeDOS 1.4</td>              <td>DOSLFN 0.41f</td>  <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> </tr>

<tr> <td>MS-DOS 6.22</td>              <td>None</td>          <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> </tr>
<tr> <td>MS-DOS 6.22</td>              <td>DOSLFN 0.41f</td>  <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅</td> </tr>

<tr> <td>PC-DOS 7.0 </td>              <td>None</td>          <td align="center">✅</td> <td align="center"></td> <td align="center"></td>    <td align="center"></td>   </tr>
<tr> <td>PC-DOS 7.1 </td>              <td>None</td>          <td align="center">✅</td> <td align="center"></td> <td align="center"></td>    <td align="center"></td>   </tr>

<tr> <td>SvarDOS 2024‑09‑15</td>       <td>None</td>          <td align="center">✅</td> <td align="center"></td> <td align="center"></td>    <td align="center"></td>   </tr>

<tr> <td>Windows 3.11</td>             <td>None</td>          <td align="center">✅</td> <td align="center"></td> <td align="center">✅</td> <td align="center">✅</td> </tr>

<tr> <td>Windows 95 (4.00.950A)</td>   <td>MS-DOS Mode</td>   <td align="center"><tt>❌(+)</tt></td> <td align="center">✅</td> <td align="center"><tt>❌(!)</tt></td> <td align="center">✅</td> </tr>
<tr> <td>Windows 95 (4.00.950A)</td>   <td>Native Mode</td>   <td align="center">✅</td> <td align="center">✅</td> <td align="center">✅<tt>❌(!)</tt></td> <td align="center">✅</td> </tr>
<tr> <td>Windows 98 (4.10.2222A)</td>  <td>MS-DOS Mode</td>   <td align="center"><tt>❌(+)</tt></td> <td align="center"></td> <td align="center"><tt>❌(!)</tt></td> <td align="center">✅</td> </tr>
<tr> <td>Windows 98 (4.10.2222A)</td>  <td>Native Mode</td>   <td align="center">✅</td> <td align="center"></td> <td align="center"><tt>❌(!)</tt></td> <td align="center">✅</td> </tr>
<tr> <td>Windows Me (4.90.3000A)</td>  <td>Native Mode</td>   <td align="center">✅</td> <td align="center"></td> <td align="center"><tt>❌(!)</tt></td> <td align="center">✅</td> </tr>

<tr> <td>Windows NT 3.51 SP5</td>      <td>NTVDM</td>         <td align="center">✅</td> <td align="center"><tt>❌(-)</td> <td align="center"><tt>❌(!)</tt></td> <td align="center"><tt>❌(!)</tt></td> </tr>
<tr> <td>Windows NT 4.0 SP6</td>       <td>NTVDM</td>         <td align="center"></td> <td align="center"></td> <td align="center"></td> <td align="center"></td> </tr>

</table>

<p>✅ Reliable detection.
<p><tt>❌(!)</tt> Errors.
<p><tt>❌(+)</tt> False positives.
<p><tt>❌(-)</tt> False negatives.


## Interrupt 21h, Function 71h, Subfunction 47h
[RBIL - Windows95 - LONG FILENAME - GET CURRENT DIRECTORY](https://fd.lod.bz/rbil/interrup/dos_kernel/217147.html)

| LFN Host         | LFN Provider  | cflag  | ah      | al      | esi
| :---             | :---          | :---   | :---    | :---    | :---
| Windows NT 3.1   |               | hang   | hang    | hang    |
| MS-DOS 6.22      |               | 0      | 0x0071  | 0x0000  |
| PC-DOS 7.0       |               | 0      | 0x0071  | 0x0000  |
| Windows NT 3.51  |               | 0      | 0x0071  | 0x0000  |
| Windows NT 4.0   |               | 0      | 0x0071  | 0x0000  |
| DOSBox-X         | Off           | 1      | 0x0071  | 0x0000  |
| FreeDOS 1.4      |               | 1      | 0x0071  | 0x0000  |
| MS-DOS 7.0       |               | 1      | 0x0071  | 0x0000  |
| MS-DOS 7.1       |               | 1      | 0x0071  | 0x0000  |
| FreeDOS 1.4      | DOSLFN 0.41f  | 0      | 0x0071  | 0x0047  | 0
| MS-DOS  6.22     | DOSLFN 0.41f  | 0      | 0x0071  | 0x0047  | 0
| MS-DOS  7.0      | DOSLFN 0.41f  | 0      | 0x0071  | 0x0047  | 0
| MS-DOS  7.1      | DOSLFN 0.41f  | 0      | 0x0071  | 0x0047  | 0
| PC-DOS  7.0      | DOSLFN 0.41f  | 0      | 0x0071  | 0x0047  | 0
| DOSBox-X         | On            | 0      | 0x0000  | 0x0000  | 0
| Windows 95 OSR1  |               | 0      | 0x0000  | 0x0000  | !0
| Windows 98 SE    |               | 0      | 0x0000  | 0x0000  | !0
