## Contents

- **Home**
  - [**Introduction**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki)
  - [**Core Concept**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki#core-concept)
- **Tooltip Elements**
  - [**Panels**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Elements#panels)
  - [**Frames**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Elements#frames)
  - [**Slots**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Elements#slots)
  - [**Icons**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Elements#icons)
  - [**Effects**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Elements#effects)
- **Tooltip Styles**
  - [**JSON Format**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Styles)
- **Tooltip Definitions**
  - [**JSON Format**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Definitions)
  - [**Fallback System**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Definitions#style-merging-fallback)
- **Tooltip Filters**
  - [**JSON Format**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Filters)
  - [**Filters**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Filters#1-always-filter)
- **Tooltip Labels**
  - [**JSON Format**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Labels)
  - [**Label Providers**](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Labels/_edit#1-rarity-label-provider)

## Example Usage

To see all features in action, check out the built-in Obscuria Tooltips resource pack (found in [assets/](https://github.com/ObscuriaLithium/obscure-tooltips/tree/master/common/src/main/resources)).

## Overriding

If you want to completely disable the built-in tooltips from the mod, you can override the Obscure Tooltips definition files in your resource pack. Just follow the standard Minecraft resource override rules and apply the `obscure_tooltips:never` filter. This ensures that none of the default styles will ever be applied to any item.

## Hotswap

While developing a resource pack, you can quickly reload your changes in-game by pressing `F3 + T` inside a Minecraft world.