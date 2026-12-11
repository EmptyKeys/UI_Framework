# Empty Keys UI Framework

Empty Keys UI is a XAML-based user interface library for games. Screens are built from controls, panels and shapes,
laid out by a measure and arrange pass, connected to view models by data binding, and given their look by styles,
templates and themes. It works like WPF, so screens are designed in Visual Studio's XAML designer.

[API Docs](https://emptykeys.github.io/UI_Framework/index.html)

[NuGet](https://www.nuget.org/profiles/EmptyKeys)

## Packages

| Package | Contents |
|---|---|
| `EmptyKeysUI_MonoGame` | The library (`EmptyKeys.UserInterface`, netstandard2.0), its core types and the MonoGame renderer. |
| `EmptyKeysUI_Generator` | The UI generator `ekUiGen`, which turns XAML into C# code (Windows, .NET Framework 4.8). |

## Repositories

- [UI_Engines](https://github.com/EmptyKeys/UI_Engines): the engine-specific parts, open source. MonoGame and Stride
  renderers, input devices, textures, fonts and sounds. A new engine is supported by implementing the same classes.
- [UI_Generator](https://github.com/EmptyKeys/UI_Generator): the UI generator and the designer assembly for Visual
  Studio, open source.
- [UI_Examples](https://github.com/EmptyKeys/UI_Examples): example projects.

# Features

## Engine agnostic
The library runs on .NET and .NET Framework (netstandard2.0) and draws through a renderer of the game engine, with
the game's own graphics device. MonoGame is supported out of the box; the Stride renderer is in UI_Engines.

## XAML to code
Screens are written in standard WPF XAML. The UI generator turns them into C# classes at build time, finds the fonts
they use and generates sprite font definitions for them, and copies the images the markup uses. It can also convert
SVG files into XAML images. For content the game loads at run time (mods, downloaded screens) `XamlLoader` builds a
screen or a resource dictionary from XAML, limited to the types, images and properties the game allows.

## Styles and themes
Styles, triggers, control templates and data templates work as in WPF. Built-in themes: Empty Keys, Dark, Light,
Fluent Dark and Fluent Light, each a resource dictionary with a style for every control.

## Controls
Buttons, check boxes, combo boxes, text boxes, list boxes, data grids, tree views, tab controls, menus, context menus,
sliders, progress bars, scroll viewers, windows, message boxes, tool tips, charts and more. Text blocks support
markup for bold, italic, colors, sizes and fonts. Shapes, geometries, gradients, render transforms and SVG images
draw vector graphics.

## Built for games
Keyboard, mouse, gamepad and touch input. Commands, key and gamepad bindings, an input map the player can rebind,
directional focus for gamepads, glyphs of keys and gamepad buttons, hint bars and an on-screen keyboard. Text input
uses the keyboard layout of the system; input methods (IME) are supported through an input method state the game
provides.

## MVVM
The Model-View-ViewModel pattern is fully supported: `BindableBase` and `ViewModelBase` for view models,
`RelayCommand` and `AsyncRelayCommand` for commands, `ServiceManager` for services such as message boxes, and
`ScreenManager` for games with several screens (a HUD, menus over it, full-screen settings).

## Animations
Storyboards animate properties, started from code, event triggers or data triggers: float, color, point, thickness
and object animations, key frames and easing functions. `AnimatedImage` and image brushes play image animations.

## DPI aware
If the DPI changes, the UI is scaled automatically. This is useful for mobile development (phones, tablets).

## Free
The library is free for use under the MIT License. The UI generator and the engine renderers are open source on
GitHub.
