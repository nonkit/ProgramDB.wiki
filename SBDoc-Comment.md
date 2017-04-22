# SBDoc Comment Specification
Version 0.4b

[SBDoc](https://github.com/nonkit/SBDoc) is a project for a tool to generate document from Small Basic source code, like JSDoc or CppDoc.  SBDoc will parse keywords in comments in Small Basic source.  Some of keywords are used in Program Database (this project).
## Keywords
These keywords are case insensitive.

**Version**<br>
**Copyright**<br>
**Repository**<br>
**Challenge**<br>
**Program ID**<br>
**Last update**<br>
**param**<br>
**return**

## Document Comment
Document comments start with three single quotes.

## Sample Comments
```
''' Program Database
''' Version 0.5b
''' Copyright © 2014-2015 Nonki Takahashi.  The MIT License.
''' Repository https://programdbsb.codeplex.com
''' Program ID HMK932
''' Last update 2015-12-14
Sub Compare
  ''' param text1, text2
  ''' return eq = "True" if text1 = text2
EndSub
Sub UnselectLine
  ''' param lOp - left operation "", "AND" or "OR"
  ''' param i - index of line array
  ''' return line[i](i) - "" if unselected
EndSub
```

## Sample Output

---

# .\ProgramDB.sb
<table>
  <tr><td><b>Version</b></td><td>0.5b</td></tr>
  <tr><td><b>Copyright</b></td><td>© 2014-2015 Nonki Takahashi.  The MIT License.</td></tr>
  <tr><td><b>Repository</b></td><td><a href="https://programdbsb.codeplex.com">https://programdbsb.codeplex.com</a></td></tr>
  <tr><td><b>Program ID</b></td><td><a href="http://smallbasic.com/program/?HMK932-1">HMK932-1</a></td></tr>
  <tr><td><b>Last update</b></td><td>2015-12-14</td></tr>
</table>

## Main
### Calls
* Compare()
* UnselectLine()
## Subroutines Summary
| **subroutine** | **description** |
| --- | --- |
| Compare() | |
| UnselectLine() | |
## Subroutines Detail
### Compare()
(description for Compare)
<dl>
  <dt>Parameters</dt>
  <dd><b>text1</b><br>(description)</dd>
  <dd><b>text2</b><br>(description)</dd>

  <dt>Returns</dt>
  <dd><b>eq</b><br>"True" if text1 = text2</dd>
</dl>

---

### UnselectLine()
(description for UnselectLine)
<dl>
  <dt>Parameters</dt>
  <dd><b>lOp</b><br>left operation "", "AND" or "OR"</dd>
  <dd><b>i</b><br>index of line array</dd>

  <dt>Returns</dt>
  <dd><b>line[i]</b><br>"" if unselected</dd>
</dl>

---