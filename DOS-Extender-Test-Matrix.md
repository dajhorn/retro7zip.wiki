### Maximum Free Memory Reported by Interrupt 31h Function 05h

<table>
<tr><td align="center" colspan="4">DOS Extender</td><td align="center" colspan="2">Host</td></tr>
<tr><td><b>Causeway 4.05</a></td><td><b>DOS/32A 9.2.1</b></td><td><b>DOS/4GP 2.01a</b></td><td><b>DOS/4GW 1.97</b></td><td>Distribution</td><td>Memory Manager</td></tr>

<tr><td><mark>1 GiB</mark></mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>FreeDOS 1.4</td><td>None</td></tr>
<tr><td><mark>2 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>FreeDOS 1.4</td><td>HimemX 3.38</td></tr>
<tr><td>128 MiB</td><td>256 MiB (!)</td><td>8 MiB</td><td>8 MiB</td><td>FreeDOS 1.4</td><td>Jemm 5.84 with defaults</td></tr>
<tr><td><mark>2 GiB</mark></td><td>3 MiB (!)</td><td>12 MiB</td><td>12 MiB</td><td>FreeDOS 1.4</td><td>Jemm 5.84 with MAX=0</td></tr>
<tr><td><mark>4 GiB</mark></td><td>3 MiB (!)</td><td>8 MiB</td><td>8 MiB</td><td>FreeDOS 1.4</td><td>Jemm 5.84 with MAX=4194304</td></tr>

<tr><td>64 MiB</td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>MS-DOS 6.22</td><td>None</td></tr>
<tr><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td>MS-DOS 6.22</td><td>HIMEM.SYS 3.10</td></tr>
<tr><td><mark>1 GiB</mark></td><td>64 MiB</td><td>32 MiB</td><td>32 MiB</td><td>MS-DOS 6.22</td><td>HIMEM.SYS 3.10 + EMM386.EXE 4.49</td></tr>

<tr><td>64 MiB</td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>PC-DOS 7.0 </td><td>None</td></tr>
<tr><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td>PC-DOS 7.0</td><td>HIMEM.SYS 3.15</td></tr>
<tr><td>32 MiB</td><td>64 MiB</td><td>32MiB</td><td>32 MiB</td><td>PC-DOS 7.0</td><td>HIMEM.SYS 3.15 + EMM386.EXE</td></tr>

<tr><td>64 MiB</td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>PC-DOS 7.1 </td><td>None</td></tr>
<tr><td><mark>2 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>PC-DOS 7.1</td><td>HIMEM.SYS 3.15</td></tr>
<tr><td>440 KiB (!)</td><td>180 KiB (!)</td><td>Error 1010 (!)</td><td>Error 1307 (!)</td><td>PC-DOS 7.1</td><td>HIMEM.SYS 3.15 + EMM386.EXE</td></tr>

<tr><td><mark>1 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>SvarDOS 2024-09-15</td><td>None</td></tr>
<tr><td><mark>2 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td>SvarDOS 2024-09-15</td><td>HimemX 3.34</td></tr>

<tr><td>actual</td><td>actual</td><td>actual</td><td>actual</td><td>Windows 95</td><td>DPMI 4.00.950A</td></tr>
<tr><td>actual</td><td>actual</td><td>actual</td><td>actual</td><td>Windows 98 SE</td><td>DPMI 4.10.2222A</td></tr>
<tr><td>actual</td><td>actual</td><td>actual</td><td>actual</td><td>Windows Me</td><td>DPMI 4.90.3000A</td></tr>

</table>

(!) Indicates likely bugs.

<ins>Notes</ins>
* All values are rounded up to the nearest MiB.
* Jemm artificially restricts VCPI clients to 128 MiB by default.
* DOG/4G Professional 2.01a is the final upstream release by Tenberry.
* Open Watcom v2 bundles Causeway 4.05, DOS/32A 9.2.1, and DOS/4GW 1.97