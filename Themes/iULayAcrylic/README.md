# iULayAcrylic theme for Windows 11 File Explorer Styler

One dark acrylic material for the File Explorer context menu (short Windows 11 menu and "Show more options" overflow) and the drop-down menus. The command bar, navigation bar, Home, Gallery and details pane get transparent backgrounds, so they show the window backdrop (for example from the Translucent Windows mod).

The same recipe is used in every piece, so the shell looks like a single surface: blur 24, tint `#202020` at 80%, 1 px border `#26FFFFFF` (white at 15%) and corner radius 8. Companion themes with the same recipe exist for the other styler mods (taskbar flyouts, notification center and jump lists, Start menu, File Explorer menus, Settings).

**Author**: [weslleyrufinow](https://github.com/weslleyrufinow)

![Screenshot](screenshot.png)

## Notes

- Designed and tested for dark mode on Windows 11 26H2 (build 26300), Windows 11 File Explorer Styler version 1.7.2.
- To change the material, replace `TintOpacity="0.8"` (and `TintColor`) in all targets.

## Manual installation

To import the theme manually, follow these steps:

* Open the **Windows 11 File Explorer Styler** mod in Windhawk.
* Go to the **Settings** tab and select **Textual mode**.
* Copy the content below into the text box and click **Save settings**.

<details>
<summary>Content to import (click to expand)</summary>

```yaml
controlStyles:
  - target: 'Microsoft.UI.Xaml.Controls.Primitives.CommandBarFlyoutCommandBar > Grid#LayoutRoot > Grid#OuterContentRoot > Grid#ContentRoot > Grid#PrimaryItemsRoot'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Grid#OuterOverflowContentRootV2'
    styles:
      - 'CornerRadius=8'
  - target: 'Grid#OuterOverflowContentRootV2 > Grid#OverflowContentRoot > CommandBarOverflowPresenter#SecondaryItemsControl > Grid#LayoutRoot'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Grid#SecondaryItemsControlShadowWrapper > CommandBarOverflowPresenter#SecondaryItemsControl > Grid#LayoutRoot'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'MenuFlyoutPresenter'
    styles:
      - 'CornerRadius=8'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'FileExplorerExtensions.CommandBarControl_Wave1 > Grid, Grid#CommandBarControlRootGrid'
    styles:
      - 'Background=Transparent'
      - 'BorderThickness=0,0,0,1'
      - 'BorderBrush=#26FFFFFF'
  - target: 'CommandBar#FileExplorerCommandBar'
    styles:
      - 'Background=Transparent'
  - target: 'Grid#NavigationBarControlGrid'
    styles:
      - 'Background=Transparent'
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
      - 'Background=Transparent'
  - target: 'StackPanel#DetailsViewThumbnail > Grid'
    styles:
      - 'Background=Transparent'
```

</details>
