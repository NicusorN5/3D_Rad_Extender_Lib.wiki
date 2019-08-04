Shows a message box with a custom flag.

# Behiavour 
Same as * [MSGBOX](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/MSGBOX) but supports any flag as the first parameter.

A table of values as a example:

| Character value                          | FLAG | T  | h   | i   | s   |    | i   | s   |    | a  |    | m   | e   | s   | s   | a  | g   | e   | \0 | T  | h   | i   | s   |    | i   | s   |    | a  |    | t   | i   | t   | l   | e   | \0 |
|------------------------------------------|------|----|-----|-----|-----|----|-----|-----|----|----|----|-----|-----|-----|-----|----|-----|-----|----|----|-----|-----|-----|----|-----|-----|----|----|----|-----|-----|-----|-----|-----|----|
| Numeric ASCII value stored in the float* | 48   | 84 | 104 | 105 | 115 | 32 | 105 | 115 | 32 | 97 | 32 | 109 | 101 | 115 | 115 | 97 | 103 | 101 | 0  | 84 | 104 | 105 | 115 | 32 | 105 | 115 | 32 | 97 | 32 | 116 | 105 | 116 | 108 | 101 | 0  |


See this page for [Flags](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-messagebox)

# Definition
```cpp
void DLLEXPORT ShowMessageBox(float *args)
{
	int flag = (int)args[0];
	ShowMessageBoxFlags(args + 1, flag);
}
```
See [ShowMessageBoxFlags](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ShowMessageBoxFlags) .

#Notes
1.) Parameters buffer size is 255 but only 253 characters can be used for the strings and the first parameter is the flag, one float value being 0 that separates the two strings.