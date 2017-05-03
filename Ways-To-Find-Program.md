# Ways To Find Program
|Contents|
|---|
|[Using Program Finder](#Using-Program-Finder)|
|[Using PowerShell Select-String Cmdlet](#Using-PowerShell-Select-String-Cmdlet)
|&nbsp;[Find Program Name](#Find-Program-Name)|
|&nbsp;[Find Text from Programs](#Find-Text-from-Programs)|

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
## Using PowerShell Select-String Cmdlet
### Find Program Name
1. Run PowerShell
```
Windows PowerShell
Copyright (C) 2016 Microsoft Corporation. All rights reserved.

PS C:\Users\Nonki> cd OneDrive\Documents\SmallBasic
PS C:\Users\Nonki\OneDrive\Documents\SmallBasic> dir */*program*.s*b*
```
### Find Text from Programs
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