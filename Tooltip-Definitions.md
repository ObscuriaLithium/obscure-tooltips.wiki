Resource Pack Directory: `assets/<modid>/tooltips/definition/`

Definition files determine which items a style should apply to, based on the specified filter. In the example below, the style located at `assets/obscure_tooltips/tooltips/style/default.json` will be applied to **all items**:

```yaml
{
  "priority": 0,
  "style": "obscure_tooltips:default",
  "filter": {
    "type": "obscure_tooltips:always"
  }
}
```

The **priority** field is used in the style fallback system. For more details, see [Style Fallback System](https://github.com/ObscuriaLithium/obscure-tooltips/wiki/Tooltip-Styles#style-merging-fallback).