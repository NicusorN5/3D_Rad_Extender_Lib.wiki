# Behiavour
Shows a message box with the retry and cancel buttons and no icon.

# Definition
```cpp
void DLLEXPORT ShowMsgBoxRetryCancel(float *args)
{
	ShowMessageBoxFlags(args, MB_RETRYCANCEL);
}
```
# Notes
Uses the internal [ShowMessageBoxFlags](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ShowMessageBoxFlags) function.