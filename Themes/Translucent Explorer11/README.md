# Translucent Explorer 11 theme for Windows 11 File Explorer Styler

A theme that modifies the WinUI elements of Windows 11 File Explorer to a transparent/translucent background.

**Author**: [Undisputed00x](https://github.com/Undisputed00x)

![Screenshot](screenshot.png)

The theme uses Acrylic as the background material by default. It can be changed with the mod's 'Translucent background effect' setting.

## Theme selection

The theme is integrated into the mod and can be selected directly from the mod's
settings:

* Open the Windows 11 File Explorer Styler mod in Windhawk.
* Go to the "Settings" tab.
* Select the theme and save the settings.

## Manual installation

The theme styles can also be imported manually. To do that, follow these steps:

* Open the Windows 11 File Explorer Styler mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
backgroundTranslucentEffect: acrylic
controlStyles:
  - target: FileExplorerExtensions.CommandBarControl_Wave1 > Grid, Grid#CommandBarControlRootGrid
    styles:
      - Background=Transparent
      - BorderThickness=0,0,0,1
      - BorderBrush=#40A0A0A0
  - target: CommandBar#FileExplorerCommandBar
    styles:
      - Background=Transparent
  - target: Grid#NavigationBarControlGrid
    styles:
      - Background=Transparent
  - target: TabViewItem > Grid#LayoutRoot > Canvas > Microsoft.UI.Xaml.Shapes.Path#SelectedBackgroundPath
    styles:
      - Fill=#40404040
  - target: Grid#HomeViewRootGrid
    styles:
      - Background=Transparent
  - target: FileExplorerExtensions.GalleryViewControl#GalleryViewControl > Grid
    styles:
      - Background=Transparent
  - target: Microsoft.UI.Xaml.Controls.Grid#GalleryRootGrid
    styles:
      - Background=Transparent
  - target: ToolTip
    styles:
      - Background:=<AcrylicBrush TintColor="#121212" Opacity="0.3"/>
  - target: Microsoft.UI.Xaml.Controls.Primitives.CommandBarFlyoutCommandBar
    styles:
      - SystemBackdrop:=<WindhawkBlur BlurAmount="30" TintColor="{ThemeResource SystemChromeMediumLowColor}" TintOpacity="0.3"/>
  - target: MenuFlyoutPresenter
    styles:
      - SystemBackdrop:=<WindhawkBlur BlurAmount="30" TintColor="{ThemeResource SystemChromeMediumLowColor}" TintOpacity="0.3"/>
  - target: Grid#DetailsViewControlRootGrid
    styles:
      - Background=Transparent
  - target: StackPanel#DetailsViewThumbnail > Grid
    styles:
      - Background=Transparent
```
</details>
