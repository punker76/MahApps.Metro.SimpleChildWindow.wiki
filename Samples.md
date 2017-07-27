### Usage

Directly in `XAML`

```xaml
<simpleChildWindow:ChildWindow
                 IsOpen="{Binding IsChildWindowOpenOrNotProperty}"
                 HorizontalContentAlignment="Stretch"
                 VerticalContentAlignment="Stretch"
                 Padding="15"
                 ChildWindowImage="Error"
                 Title="TestChild 1">
  <Grid>
  </Grid>
</simpleChildWindow:ChildWindow>
```

Or with the `ChildWindowManager`

```csharp
private async void OpenAChildWindow_OnButtonClick(object sender, RoutedEventArgs e)
{
  // opens a cool child window
  await this.ShowChildWindowAsync(new CoolChildWindow() { IsModal = false });
}
```

#### Overlay with Opacity

A modal `ChildWindow` uses by default the `GrayBrush3` from [MahApps](http://mahapps.com) for the `OverlayBrush`. So the overlay hides the complete content. You can use a `SolidColorBrush` with an opacity to make the overlay transparent.

```xaml
<simpleChildWindow:ChildWindow.OverlayBrush>
  <SolidColorBrush Opacity="0.8" Color="{StaticResource Gray2}" />
</simpleChildWindow:ChildWindow.OverlayBrush>
```

![image](https://user-images.githubusercontent.com/658431/28667983-2dc89d38-72ce-11e7-9195-b5cc56ebb095.png)

#### Stretch with Margin

![2014-12-13_23h46_00](https://user-images.githubusercontent.com/658431/28338627-de8c2890-6c09-11e7-99c3-c424e2c588a2.png)

#### Without Shadow

![2014-12-13_23h46_16](https://user-images.githubusercontent.com/658431/28338628-dea5f8e2-6c09-11e7-8349-8bce5cf7a1c8.png)

#### AutoSize

![2014-12-13_23h46_32](https://user-images.githubusercontent.com/658431/28338629-dea8afba-6c09-11e7-8b7d-cf7e2db2fa82.png)

#### With Icon or IconTemplate

![2014-12-14_21h20_55](https://user-images.githubusercontent.com/658431/28338630-deacb9ca-6c09-11e7-8bdf-054fb008afd6.png)
