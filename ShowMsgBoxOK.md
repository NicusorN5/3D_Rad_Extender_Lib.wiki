# Behiavour
Shows a message box with an OK button and no icon.

# Definition
```cpp
void DLLEXPORT ShowMsgBoxOK(float *args)
{
	ShowMessageBoxFlags(args, MB_OK);
}
```
# Notes
Uses the internal [ShowMessageBoxFlags](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ShowMessageBoxFlags) function.