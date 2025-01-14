### Maximum Free Memory Reported by Interrupt 31h Function 05h on Large Memory Machines

<table>
<tr><td align="center" colspan="2">DOS Host<td align="center" colspan="5">DOS Extender</td></td></tr>
<tr><td>Distribution</td><td>Memory Manager</td><td><b>Causeway 4.05</a></td><td><b>DOS/32A 9.2.1</b></td><td><b>DOS/4GP 2.01a</b></td><td><b>DOS/4GW 1.97</b></td><td><b>PMODE/W 1.33</b></td></tr>

<tr><td>DOSBox-X</td><td></td><td></td><td></td><td></td><td></td><td></td></tr>

<tr><td>FreeDOS 1.4</td><td>None</td><td><mark>1 GiB</mark></mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>FreeDOS 1.4</td><td>HimemX 3.38</td><td><mark>2 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>FreeDOS 1.4</td><td>Jemm 5.84 with defaults</td><td>128 MiB</td><td>256 MiB (!)</td><td>8 MiB</td><td>8 MiB</td><td></td></tr>
<tr><td>FreeDOS 1.4</td><td>Jemm 5.84 with MAX=0</td><td><mark>2 GiB</mark></td><td>3 MiB (!)</td><td>12 MiB</td><td>12 MiB</td><td></td></tr>
<tr><td>FreeDOS 1.4</td><td>Jemm 5.84 with MAX=4194304</td><td><mark>4 GiB</mark></td><td>3 MiB (!)</td><td>8 MiB</td><td>8 MiB</td><td></td></tr>

<tr><td>MS-DOS 6.22</td><td>None</td><td>64 MiB</td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>MS-DOS 6.22</td><td>HIMEM.SYS 3.10</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>MS-DOS 6.22</td><td>HIMEM.SYS 3.10 + EMM386.EXE 4.49</td><td>32 MiB</td><td>64 MiB</td><td>32 MiB</td><td>32 MiB</td><td></td></tr>

<tr><td>PC-DOS 7.0 </td><td>None</td><td>64 MiB</td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>PC-DOS 7.0</td><td>HIMEM.SYS 3.15</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>PC-DOS 7.0</td><td>HIMEM.SYS 3.15 + EMM386.EXE</td><td>32 MiB</td><td>64 MiB</td><td>32MiB</td><td>32 MiB</td><td></td></tr>

<tr><td>PC-DOS 7.1 </td><td>None</td><td>64 MiB</td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>PC-DOS 7.1</td><td>HIMEM.SYS 3.15</td><td><mark>2 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>PC-DOS 7.1</td><td>HIMEM.SYS 3.15 + EMM386.EXE</td><td>440 KiB (!)</td><td>180 KiB (!)</td><td>Error 1010 (!)</td><td>Error 1307 (!)</td><td></td></tr>

<tr><td>SvarDOS 2024‑09‑15</td><td>None</td><td><mark>1 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>SvarDOS 2024‑09‑15</td><td>HimemX 3.34</td><td><mark>2 GiB</mark></td><td><mark>2 GiB</mark></td><td>64 MiB</td><td>64 MiB</td><td></td></tr>

<tr><td>Windows 3.11</td><td>DPMI 0.9</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td>64 MiB</td><td></td></tr>
<tr><td>Windows 95 (4.00.950A)</td><td>DPMI 0.9</td><td>512 MiB (§)</td><td>512 MiB (§)</td><td>512 MiB (§)</td><td>512 MiB (§)</td><td></td></tr>
<tr><td>Windows 95 (4.00.950A)</td><td>DPMI 0.9 + rloew patchmem 7.2</td><td>3 GiB</td><td>3 GiB</td><td>DOS/16M Error 6 (☼)</td><td>DOS/16M Error 6 (☼)</td><td></td></tr>
<tr><td>Windows 98 (4.10.2222A)</td><td>DPMI 0.9</td><td>1 GiB (§)</td><td>1 GiB (§)</td><td>1 GiB (§)</td><td>1 GiB (§)</td><td></td></tr>
<tr><td>Windows 98 (4.10.2222A)</td><td>DPMI 0.9 + rloew patchmem 7.2 </td><td>3 GiB</td><td>3 GiB</td><td>DOS/16M Error 6 (☼)</td><td>DOS/16M Error 6 (☼)</td><td></td></tr>
<tr><td>Windows Me (4.90.3000A)</td><td>DPMI 0.9</td><td>1.9 GiB (§)</td><td>1.9 GiB (§)</td><td>DOS/16M Error 6 (☼)</td><td>DOS/16M Error 6 (☼)</td><td></td></tr>
<tr><td>Windows Me (4.90.3000A)</td><td>DPMI 0.9 + rloew patchmem 7.2</td><td>4 GiB</td><td>4 GiB</td><td>DOS/16M Error 6 (☼)</td><td>DOS/16M Error 6 (☼)</td><td></td></tr>

<tr><td>Windows NT 3.51 SP5</td><td>DPMI 0.9</td><td></td><td></td><td>64 MiB</td><td></td><td></td></tr>
<tr><td>Windows NT 4.0 SP6</td><td>DPMI 0.9</td><td></td><td></td><td></td><td></td><td></td></tr>

</table>

<p>(!) Indicates likely bugs.
<br>(§) The vanilla Win9X kernel is unstable or unbootable with more physical memory.
<br>(☼) The DOS/4G family of extenders fail outright when the DPMI host exposes more than 2 GiB of physical memory.

<ins>Notes</ins>
* All values are rounded to the nearest binary unit.
* Jemm artificially restricts VCPI clients to 128 MiB by default.
* DOG/4G Professional 2.01a is the final upstream release by Tenberry.
* Open Watcom v2 bundles and has project templates for:
  - [Causeway](https://github.com/open-watcom/open-watcom-v2/tree/master/contrib/extender/causeway)
  - [DOS/32A](https://github.com/open-watcom/open-watcom-v2/tree/master/contrib/extender/dos32a)
  - [DOS/4GW](https://github.com/open-watcom/open-watcom-v2/tree/master/bld/redist/dos4gw)
  - [PMODE/W](https://github.com/open-watcom/open-watcom-v2/tree/master/bld/redist/pmodew)