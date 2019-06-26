Shows the mouse cursor.

# Behiavour

Shows the mouse cursor after HideMouseCursor was called, so that's why `HideMouseCursor` should be called first. This function takes no parameters. This function does the opposite of what `HideMouseCursor` does.

# Definition

```cpp
void DLLEXPORT ShowMouseCursor(float* atgs)
{
	ShowCursor(true);
}
```
# Notes
1.) Takes no effect if `HideMouseCursor()` wasn't called before.
2.) Known issue on the given project, play testing it the second time, the mouse functions dont work anymore.