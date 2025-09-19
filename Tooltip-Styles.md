Resource Pack Directory: `assets/<modid>/tooltips/style/`

Style files simply combine elements to define the visual appearance of a style. In the example below, elements are referenced from `assets/obscure_tooltips/tooltips/element/<element_id>/default.json`. Here, `<element_id>` can be `panel`, `frame`, `slot`, `icon`, etc.

```yaml
{
  "panel": "obscure_tooltips:default", # Optional
  "frame": "obscure_tooltips:default", # Optional
  "slot": "obscure_tooltips:default",  # Optional
  "icon": "obscure_tooltips:default",  # Optional
  "effects": []
}
```

Note that while the effects array can be empty, it is **not optional** and must be explicitly included, even if empty.

# Style Merging (Fallback)

A key feature of Obscure Tooltips is the **style merging system**. When an item matches multiple Definition files, the styles from these definitions are **combined according to the following rules**:
1. The style with the **highest priority** becomes the base.
2. Any **empty fields** (i.e., Optional elements not defined) in this base style are filled in from the next style in priority. This process continues through all matching styles, in order of priority.
3. The **effect lists** from all styles are merged together.

**Why is this useful?**

Suppose you create a `default.json` style with **minimal priority**, fill in all elements (panel, frame, slots, icons, etc.), and set its filter to `obscure_tooltips:always`. This style will apply to **all items** by default.

Next, you create an `enchanted.json` style for enchanted items, define a **fancy frame** and **glow effects**, but leave other elements (like the panel) empty. You set a **higher priority** and a filter for enchanted items only.

**Now:**
- All items will use `default.json` as their base style.
- Enchanted items will **override the base frame** and gain the additional glow effect from `enchanted.json`.
- Any undefined fields in `enchanted.json` will **fall back** to the corresponding fields in `default.json`.

This system allows you to **layer styles**, avoid repetition, and easily create complex tooltip designs that automatically adapt to different item types.