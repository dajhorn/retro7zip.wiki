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