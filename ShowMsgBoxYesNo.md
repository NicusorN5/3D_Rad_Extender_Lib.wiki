# Behiavour
Shows a message box with the yes and no buttons and no icon.

# Definition
```cpp
void DLLEXPORT ShowMsgBoxYesNo(float *args)
{
	ShowMessageBoxFlags(args, MB_YESNO);
}
```
# Notes
Uses the internal [ShowMessageBoxFlags](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ShowMessageBoxFlags) function.