# Behiavour
Shows a message box with an OK button and a information icon.

# Definition
```cpp
void DLLEXPORT ShowMsgBoxOKInform(float *args)
{
	ShowMessageBoxFlags(args, MB_OK+MB_ICONINFORMATION);
}
```
# Notes
Uses the internal [ShowMessageBoxFlags](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ShowMessageBoxFlags) function.