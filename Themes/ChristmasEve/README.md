# ChristmasEve theme for Windows 11 File Explorer Styler

A glass File Explorer with a snowy command bar, and a right-click menu with a ribbon border, small fir trees in the corner and a red highlight.

**Author**: [Remoan-Toumani](https://github.com/Remoan-Toumani)

![Screenshot](screenshot.png)

![Screenshot](screenshotmenu.png)

## Notes

- Designed for dark mode, and tested on Windows 11 build 26300 at 125% scaling.
- Highlights that follow the Windows accent color look best with a red accent such as `#B01E36`.
- For the green glass in the screenshots, also install the [Translucent Windows](https://windhawk.net/mods/translucent-windows) mod with **Background effects** set to **Blur (AccentBlurBehind)** and the color blend set to `B00A3226`, and set the styler's **Translucent background effect** setting to **Windows default**. Without it, the theme uses the styler's **Acrylic** effect, which has no green tint.
- In light mode, the menus and tooltips keep their dark colors, but some of the menu icons are hard to see, since Windows draws them for a light background. The rest of the window follows the Windows mode.
- The folder icons and the gold icon details are not part of the theme.
- Matching themes: [Taskbar](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/blob/main/Themes/ChristmasEve/README.md), [Start Menu](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/ChristmasEve/README.md), [Notification Center](https://github.com/ramensoftware/windows-11-notification-center-styling-guide/blob/main/Themes/ChristmasEve/README.md).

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
styleConstants:
  - 'Bar=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Offset="0" Color="#8C14593F"/><GradientStop Offset="0.6" Color="#8C0B3528"/><GradientStop Offset="1" Color="#8C0A2A3A"/></LinearGradientBrush>'
  - 'Bar2=<ImageBrush Stretch="UniformToFill" AlignmentX="Right" AlignmentY="Center" ImageSource="https://raw.githubusercontent.com/ramensoftware/windows-11-file-explorer-styling-guide/refs/heads/main/Themes/ChristmasEve/Assets/explorer-bar.png"/>'
  - 'Ribbon=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Offset="0" Color="#FFE23B4E"/><GradientStop Offset="0.5" Color="#FFF6CF73"/><GradientStop Offset="1" Color="#FF2FA567"/></LinearGradientBrush>'
  - 'Menu=<WindhawkBlur BlurAmount="22" TintColor="#0A3026" TintOpacity="0.76"/>'
  - 'MenuOpaque=#0A3026'
  - 'MenuArt=<ImageBrush Stretch="None" AlignmentX="Right" AlignmentY="Bottom" ImageSource="https://raw.githubusercontent.com/ramensoftware/windows-11-file-explorer-styling-guide/refs/heads/main/Themes/ChristmasEve/Assets/menu-art.png"/>'
controlStyles:
  - target: 'Grid#NavigationBarControlGrid'
    styles:
      - 'Background:=$Bar'
  - target: 'FileExplorerExtensions.CommandBarControl_Wave1 > Grid, Grid#CommandBarControlRootGrid'
    styles:
      - 'Background:=$Bar2'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=0,0,0,2'
  - target: 'CommandBar#FileExplorerCommandBar'
    styles:
      - 'Background=Transparent'
  - target: 'TabViewItem > Grid#LayoutRoot > Canvas > Microsoft.UI.Xaml.Shapes.Path#SelectedBackgroundPath'
    styles:
      - 'Fill=#8C14593F'
  - target: 'Grid#HomeViewRootGrid'
    styles:
      - 'Background=Transparent'
  - target: 'FileExplorerExtensions.GalleryViewControl#GalleryViewControl > Grid'
    styles:
      - 'Background=Transparent'
  - target: 'Microsoft.UI.Xaml.Controls.Grid#GalleryRootGrid'
    styles:
      - 'Background=Transparent'
  - target: 'Grid#DetailsViewControlRootGrid'
    styles:
      - 'Background=#400F4433'
  - target: 'StackPanel#DetailsViewThumbnail > Grid'
    styles:
      - 'Background=Transparent'
  - target: 'ToolTip'
    styles:
      - 'Background=$MenuOpaque'
      - 'BorderBrush=#99F6CF73'
      - 'RequestedTheme=Dark'
  - target: 'Microsoft.UI.Xaml.Controls.Primitives.CommandBarFlyoutCommandBar > Grid#LayoutRoot > Grid#OuterContentRoot > Grid#ContentRoot > Grid#PrimaryItemsRoot'
    styles:
      - 'Background:=$Menu'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=12'
      - 'RequestedTheme=Dark'
  - target: 'Microsoft.UI.Xaml.Controls.Primitives.CommandBarFlyoutCommandBar > Grid#LayoutRoot@ExpansionStates > Grid#OuterContentRoot > Grid#ContentRoot > Microsoft.UI.Xaml.Controls.Primitives.Popup#OverflowPopup'
    styles:
      - 'VerticalOffset@ExpandedUp=-5'
      - 'VerticalOffset@ExpandedDown=5'
  - target: 'Grid#OuterOverflowContentRootV2'
    styles:
      - 'CornerRadius=12'
  - target: 'CommandBarOverflowPresenter#SecondaryItemsControl > Grid#LayoutRoot'
    styles:
      - 'Background:=$Menu'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=12'
      - 'RequestedTheme=Dark'
  - target: 'Grid#SecondaryItemsControlShadowWrapper > CommandBarOverflowPresenter#SecondaryItemsControl > Grid#LayoutRoot'
    styles:
      - 'Background=$MenuOpaque'
  - target: 'CommandBarOverflowPresenter#SecondaryItemsControl > Grid#LayoutRoot > ScrollViewer'
    styles:
      - 'Background:=$MenuArt'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'Background:=$Menu'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=12'
      - 'RequestedTheme=Dark'
  - target: 'AppBarButton > Grid#Root@CommonStates > Border#AppBarButtonInnerBorder'
    styles:
      - 'Background@PointerOver=#73E23B4E'
      - 'Background@OverflowPointerOver=#73E23B4E'
      - 'Background@OverflowSubMenuOpened=#73E23B4E'
      - 'Background@Pressed=#A6B01E36'
      - 'Background@OverflowPressed=#A6B01E36'
  - target: 'CommandBar#FileExplorerCommandBar > Grid#LayoutRoot > Grid#ContentRoot > Button#MoreButton > Grid@CommonStates > ContentPresenter#ContentPresenter'
    styles:
      - 'Background@PointerOver=#73E23B4E'
      - 'Background@Pressed=#A6B01E36'
  - target: 'AppBarToggleButton > Grid#Root@CommonStates > Border#AppBarToggleButtonInnerBorder'
    styles:
      - 'Background@PointerOver=#73E23B4E'
      - 'Background@OverflowPointerOver=#73E23B4E'
      - 'Background@OverflowCheckedPointerOver=#73E23B4E'
      - 'Background@Pressed=#A6B01E36'
      - 'Background@OverflowPressed=#A6B01E36'
      - 'Background@OverflowCheckedPressed=#A6B01E36'
  - target: 'MenuFlyoutItem > Grid#LayoutRoot@CommonStates, RadioMenuFlyoutItem > Grid#LayoutRoot@CommonStates, ToggleMenuFlyoutItem > Grid#LayoutRoot@CommonStates'
    styles:
      - 'Background@PointerOver=#73E23B4E'
      - 'Background@Pressed=#A6B01E36'
  - target: 'MenuFlyoutSubItem > Grid#LayoutRoot@CommonStates'
    styles:
      - 'Background@PointerOver=#73E23B4E'
      - 'Background@SubMenuOpened=#73E23B4E'
      - 'Background@Pressed=#A6B01E36'
  - target: 'AppBarSeparator > Grid#RootGrid > Rectangle#SeparatorRectangle'
    styles:
      - 'Fill=#66F6CF73'
  - target: 'MenuFlyoutSeparator > Rectangle'
    styles:
      - 'Fill=#66F6CF73'
```
</details>
