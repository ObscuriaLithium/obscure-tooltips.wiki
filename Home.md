# Welcome to the Obscure Tooltips wiki!

The information provided here is intended to help understand the core concepts of the mod and customize it to your needs. It is recommended to browse the pages sequentially to avoid missing important details.

>⚠️ **Warning:** This wiki is relevant only for **version 3.0.0 and above**.<br>Older versions are incomplete and may be unstable.

<br>

# Core Concept

Obscure Tooltips is designed not only as a fully data-driven mod but also with a **modular approach** to content creation and management. Designing a tooltip is like using a **constructor**: complex elements are built from smaller building blocks to ensure better support, flexibility, and reusability. You can not only assemble compositions from these blocks but also create entirely new ones.

- The smallest building blocks are [Panels](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/1.-Tooltip-Elements#panels), [Frames](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/1.-Tooltip-Elements#frames), [Slots](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/1.-Tooltip-Elements#slots), [Icons](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/1.-Tooltip-Elements#icons), and [Effects](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/1.-Tooltip-Elements#effects) – JSON files that define how each element looks. These elements are **visual definitions only**: they don’t know how or where they will be used, only how they appear.

- These elements are then combined into [Styles](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/2.-Tooltip-Styles) – JSON files containing references to a Panel, a Frame, and other constituent elements. A Style is also purely descriptive and does not contain application logic.

- To apply a Style to items, [Definitions](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/3.-Tooltip-Definitions) are used – JSON files that specify a priority, a reference to a Style, and filters determining which items the Style applies to (by ID, tags, rarity, NBT, etc.).

In summary, each layer has a **single responsibility**: either describing the visual appearance or defining application rules. This separation makes maintaining and scaling your designs straightforward and efficient.