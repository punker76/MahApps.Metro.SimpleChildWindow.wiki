### ChildWindowManager

Show a child window with this method.

```csharp
public static Task ShowChildWindowAsync(this MetroWindow window,
                                        ChildWindow dialog,
                                        OverlayFillBehavior overlayFillBehavior = OverlayFillBehavior.WindowContent)
```

- `OverlayFillBehavior` : An enumeration to control the fill behavior of the behavior (full window or only the content)
