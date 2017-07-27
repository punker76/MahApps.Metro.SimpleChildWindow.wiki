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
<simpleChildWindow:ChildWindow x:Class="MahApps.Metro.SimpleChildWindow.Demo.OpacityTestChildWindow"
                               xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                               xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                               xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
                               xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
                               xmlns:simpleChildWindow="clr-namespace:MahApps.Metro.SimpleChildWindow;assembly=MahApps.Metro.SimpleChildWindow"
                               Title="Overlay with Opacity"
                               Padding="15"
                               d:DesignHeight="300"
                               d:DesignWidth="300"
                               AllowMove="True"
                               ShowCloseButton="True"
                               mc:Ignorable="d">

  <simpleChildWindow:ChildWindow.OverlayBrush>
    <SolidColorBrush Opacity="0.8" Color="{StaticResource Gray2}" />
  </simpleChildWindow:ChildWindow.OverlayBrush>

  <StackPanel Margin="20">
    <StackPanel Orientation="Horizontal">
      <Button Margin="5" Content="Import" />
      <Button Margin="5" Content="Export" />
      <Button Margin="5" Content="Reset To Default" />
    </StackPanel>
  </StackPanel>
</simpleChildWindow:ChildWindow>
```

![image](https://user-images.githubusercontent.com/658431/28668425-fa131a98-72cf-11e7-87fa-b90e26fba1e5.png)

#### Stretch with Margin

```xaml
<Grid x:Name="LayoutRoot">
  <simpleChildWindow:ChildWindow x:Name="child01"
                                 Title="TestChild 1"
                                 Padding="15"
                                 HorizontalContentAlignment="Stretch"
                                 VerticalContentAlignment="Stretch"
                                 CloseByEscape="False"
                                 IsAutoCloseEnabled="True">
    <!--  Content  -->
  </simpleChildWindow:ChildWindow>
</Grid>
```

![image](https://user-images.githubusercontent.com/658431/28668331-7d439786-72cf-11e7-86ba-576324679e52.png)

#### Without Shadow

```xaml
<Grid x:Name="LayoutRoot">
  <simpleChildWindow:ChildWindow x:Name="child02"
                                 Title="Testing..."
                                 ChildWindowHeight="300"
                                 ChildWindowWidth="400"
                                 EnableDropShadow="False">
    <!--  Content  -->
  </simpleChildWindow:ChildWindow>
</Grid>
```

![image](https://user-images.githubusercontent.com/658431/28668510-6c0f9608-72d0-11e7-938a-ae08b95bb5dd.png)

#### AutoSize

![2014-12-13_23h46_32](https://user-images.githubusercontent.com/658431/28338629-dea8afba-6c09-11e7-8b7d-cf7e2db2fa82.png)

#### With Icon or IconTemplate

![2014-12-14_21h20_55](https://user-images.githubusercontent.com/658431/28338630-deacb9ca-6c09-11e7-8bdf-054fb008afd6.png)
