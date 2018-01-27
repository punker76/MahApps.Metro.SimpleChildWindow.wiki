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
    <!--  or like the MahApps overlay
    <SolidColorBrush Opacity="0.7" Color="{StaticResource BlackColor}" />
    -->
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

#### AutoSize and GlowBrush

```xaml
<Grid x:Name="LayoutRoot">
  <simpleChildWindow:ChildWindow x:Name="child03"
                                 Title="Cool..."
                                 BorderBrush="{DynamicResource AccentBaseColorBrush}"
                                 BorderThickness="1"
                                 GlowBrush="{DynamicResource AccentColorBrush}"
                                 IsModal="False"
                                 ShowCloseButton="True">
    <!--  Content  -->
  </simpleChildWindow:ChildWindow>
</Grid>
```

![image](https://user-images.githubusercontent.com/658431/28668724-8abc3ccc-72d1-11e7-96b1-28c1e5d59aef.png)

#### Icon (IconTemplate)

```xaml
<Grid x:Name="LayoutRoot">
  <simpleChildWindow:ChildWindow x:Name="child04"
                                 Title="Cool..."
                                 BorderBrush="{DynamicResource AccentBaseColorBrush}"
                                 BorderThickness="1"
                                 GlowBrush="{DynamicResource AccentColorBrush}"
                                 ShowCloseButton="True">

  <simpleChildWindow:ChildWindow.Icon>
    <iconPacks:PackIconModern Width="22"
                              Height="22"
                              HorizontalAlignment="Center"
                              VerticalAlignment="Center"
                              Foreground="{DynamicResource IdealForegroundColorBrush}"
                              Kind="Cog" />
  </simpleChildWindow:ChildWindow.Icon>

    <!--  Content  -->
  </simpleChildWindow:ChildWindow>
</Grid>
```

![image](https://user-images.githubusercontent.com/658431/28669029-bd6a0ef0-72d2-11e7-8d8e-b40610154a87.png)

#### Movable

```xaml
<Grid x:Name="LayoutRoot">
  <simpleChildWindow:ChildWindow x:Name="child05"
                                 Title="Cool..."
                                 BorderBrush="{DynamicResource AccentBaseColorBrush}"
                                 BorderThickness="1"
                                 GlowBrush="{DynamicResource AccentColorBrush}"
                                 AllowMove="True"
                                 ShowCloseButton="True">
    <!--  Content  -->
  </simpleChildWindow:ChildWindow>
</Grid>
```

![image](https://user-images.githubusercontent.com/658431/28669055-d512d604-72d2-11e7-8347-e4eaefde83c2.png)
