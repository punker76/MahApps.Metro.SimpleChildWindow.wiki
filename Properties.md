### ChildWindow Properties

| Property | Description |
| --- | --- |
| `AllowMove` (`bool` default `false`) | The child window can be moved by the title bar |
| `IsModal` (`bool` default `true`) | The overlay takes the mouse events if an overlay brush exists (by default it is black with an opacity) |
| `OverlayBrush` (`Brush` default `Transparent`) | The brush for the overlay container. The theme defines this to a black solid brush with an opacity |
| `ShowTitleBar` (`bool` default `true`) | Show/hides the title bar |
| `TitleBarHeight` (`int` default `30`) | Sets the title bar height |
| `TitleBarBackground` (`Brush` default `WindowTitleColorBrush` from MahApps.Metro) | The title bar background |
| `TitleForeground` (`Brush` default `IdealForegroundColorBrush` from MahApps.Metro) | The title foreground |
| `Title` (`string`) | The title for the child window |
| `TitleFontSize` (`double` default `WindowTitleFontSize` from MahApps.Metro) | |
| `TitleFontFamily` (`FontFamily` default `HeaderFontFamily` from MahApps.Metro) | |
| `Icon` (`object`) | Defines an icon for the title bar |
| `IconTemplate` (`DataTemplate`) | Defines a template for the `Icon` or something else |
| `ShowCloseButton` (`bool` default `false`) | Show a close button on the title bar |
| `CloseOnOverlay` (`bool` default `false`) | If set to `true` the `ChildWindow` can be closed by clicking on the overlay. |
| `CloseByEscape` (`bool` default `true`) | If set to `true` the `ChildWindow` can be closed by the Escape key. |
| `CloseButtonStyle` (`Style` default `MetroWindowButtonStyle` from MahApps.Metro) | Defines the style for the close button |
| `CloseButtonCommand` (`ICommand`) | Defines a command for the close button. This command will be only executed if the `Close` method was called. |
| `CloseButtonCommandParameter` (`object`) | Defines a (bindable) parameter for the close button command |
| `IsOpen` (`bool`) | Show or closes the child window |
| `ChildWindowWidth` (`double`) | Defines the width for the child window |
| `ChildWindowHeight` (`double`) | Defines the height for the child window |
| `EnableDropShadow` (`bool` default `true`) | Shows a shadow (glow) around the child window |
| `GlowBrush` (`SolidColorBrush` default `Black`) | Defines the glow (shadow) for the child window |
| `BorderBrush` | Defines the brush for the child window border |
| `BorderThickness` |  Defines the border thickness for the child window |
| `FocusedElement` (`FrameworkElement`) | Which element should be focused after open the child window (if no element is defined, the first element will be focused) |
| `AllowFocusElement` (`bool` default `true`) | Defines if the child window should focus an element |
| `VerticalContentAlignment` | Defines the vertical position of the child window |
| `HorizontalContentAlignment` | Defines the horizontal position of the child window |
