## _dos_findfirst globbing behavior

| Host                 | \\?      | \\??     | ?       | ??      | ?.       | .?       | \*       | \*.\*    | \*.\*.\*     | ?{16}    |
| :---                 | ---      | ---      | ---     | ---     | ---      | ---      | ---      | ---      | ---          | ---      |
| DOSBox-X LFN=OFF     | •<br>••  | •<br>••  | •<br>•• | •<br>•• | •<br>••  | •        | 8+0      | 8+3      | errno=2      | 8+0      |
| DOSBox-X LFN=ON      | •<br>••  | •<br>••  | •<br>•• | •<br>•• | •<br>••  | •<br>••  | global   | global   | exact<br>••  | errno=18 |
| FreeDOS 1.4          | errno=18 | errno=18 | •       | •<br>•• | •        | errno=2  | 8+0      | 8+3      | errno=2      | 8+0      |
| FreeDOS 1.4 + DOSLFN | errno=2  | errno=2  | •       | ••      | •        | ••       | global   | global   | exact<br>••  | errno=2  |
| MS-DOS 7.0           | errno=18 | errno=18 | •       | •<br>•• | •        | errno=3  | 8+0      | global   | errno=3      | 8+0      |
| Windows 95 OSR1      | errno=2  | errno=2  | •       | ••      | •        | ••       | global   | global   | exact<br>••  | errno=2  |
| MS-DOS 7.1           | errno=18 | errno=18 | •       | •<br>•• | •        | errno=3  | 8+0      | 8+3      | errno=3      | 8+0      |
| Windows 98 SE        | errno=2  | errno=2  | •       | ••      | •        | ••       | global   | global   | exact<br>••  | errno=2  |
| Windows NT 3.51 SP5  | errno=18 | errno=18 | •<br>•• | •<br>•• | •<br>••  | errno=3  | 8+0      | 8+3      | errno=3      | 8+0      |
| Windows NT 4.0 SP6   | errno=18 | errno=19 | •<br>•• | •<br>•• | •<br>••  | errno=3  | 8+0      | 8+3      | errno=3      | 8+0      |

## glob.exe test program

```C
// glob.c
//
//   Test program for globbing in the OWC runtime for DOS.
//
// Compile by running:
//
//   SET WATCOM=C:\WATCOM
//   SET INCLUDE=%WATCOM%\h
//   WCC386 -bt=dos glob.c
//   WLINK system causeway file glob.o

#define __WATCOM_LFN__

#include <dos.h>
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char * argv[]) {
  struct find_t findinfo;
  int result;

  if (argc < 2)
    return 1;

  result = _dos_findfirst(argv[1], _A_SUBDIR, &findinfo);

  if (result == 0) {
    do {
      printf("%s\n", findinfo.name);
      result = _dos_findnext(&findinfo);
    } while (result == 0);
    _dos_findclose(&findinfo);
  } else {
    // The `result` always equals `_doserrno` in OWC.
    printf("ERROR _dos_findfirst result=%i\n", result);
    return 2;
  }

  return 0;
}
```