# Ways To Find Program
|Contents|
|---|
|[Using Program Finder](#using-program-finder)|
|[Using PowerShell](#using-powershell)
|&nbsp;[Find Program Name with Get-ChildItem Cmdlet](#find-program-name-with-get-childitem-cmdlet)|
|&nbsp;[Find Text from Programs with Select-String Cmdlet](#find-text-from-programs-with-select-string-cmdlet)|

## Using Program Finder
1. Run Program Folder Manager
2. Run Program Finder
```
Program Finder 0.3b
Keyword? Math_Dec2Hex
................................................................................
.......
C:\Users\Nonki\OneDrive\Documents\SmallBasic\Colors\C:\Users\Nonki\OneDrive\Docu
ments\SmallBasic\Colors\Hex2Dec.sb(10):  Math_Dec2Hex()

C:\Users\Nonki\OneDrive\Documents\SmallBasic\Colors\C:\Users\Nonki\OneDrive\Docu
ments\SmallBasic\Colors\Hex2Dec.sb(29):Sub Math_Dec2Hex
..............................................................................
Keyword?
```
## Using PowerShell
### Find Program Name with Get-ChildItem Cmdlet
1. Run PowerShell
```
Windows PowerShell
Copyright (C) 2016 Microsoft Corporation. All rights reserved.

PS C:\Users\Nonki> cd OneDrive\Documents\SmallBasic
PS C:\Users\Nonki\OneDrive\Documents\SmallBasic> dir */*program*.s*b*


    Directory: C:\Users\nonki\onedrive\documents\SmallBasic\ProgramDB


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----       01/08/2016     16:34          13467 ProgramDB.sb
-a----       08/04/2016     09:11           3664 ProgramFinder.sb
-a----       22/04/2017     13:05          15548 ProgramScanner.sb


    Directory: C:\Users\nonki\onedrive\documents\SmallBasic\ProgramDB0x


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----       01/08/2016     16:34          13467 ProgramDB.sb
-a----       23/04/2017     10:32           4173 ProgramFinder.sb
-a----       27/03/2016     20:18          15548 ProgramScanner.sb


    Directory: C:\Users\nonki\onedrive\documents\SmallBasic\Sample


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----       27/07/2016     20:06            477 Program.sb
-a----       27/07/2016     20:13            244 ProgramDirectory.sb
```
### Find Text from Programs with Select-String Cmdlet
```
PS C:\Users\Nonki\OneDrive\Documents\SmallBasic> sls -path */*.sb,*/*.smallbasic math_dec2hex

Colors\Hex2Dec.sb:10:  Math_Dec2Hex()
Colors\Hex2Dec.sb:29:Sub Math_Dec2Hex
Filter\dump01.sb:47:  Math_Dec2Hex()
Filter\dump01.sb:65:        Math_Dec2Hex()
Filter\dump01.sb:83:    Math_Dec2Hex()
Filter\dump01.sb:113:    Math_Dec2Hex()
Filter\dump01.sb:280:Sub Math_Dec2Hex
```