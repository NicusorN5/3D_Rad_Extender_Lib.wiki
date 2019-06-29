# Behiavour
Shows a message box with an OK button and a warning icon.

# Definition
```cpp
void DLLEXPORT ShowMsgBoxOKWarn(float *args)
{
	ShowMessageBoxFlags(args, MB_OK + MB_ICONWARNING);
}
```
# Notes
Uses the internal [ShowMessageBoxFlags](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ShowMessageBoxFlags) function.