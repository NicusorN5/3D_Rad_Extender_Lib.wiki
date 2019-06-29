# Behiavour
Shows a message box with the yes, no and cancel buttons and no icon.

# Definition
```cpp
void DLLEXPORT ShowMsgBoxYesNoCancel(float *args)
{
	ShowMessageBoxFlags(args, MB_YESNOCANCEL);
}
```
# Notes
Uses the internal [ShowMessageBoxFlags](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ShowMessageBoxFlags) function.