Resource Pack Directory: `assets/<modid>/tooltips/style/`

Style files simply combine elements to define the visual appearance of a style. In the example below, elements are referenced from `assets/obscure_tooltips/tooltips/element/<kind>/default.json`. Here, `<kind>` can be `panel`, `frame`, `slot`, `icon`, etc.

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