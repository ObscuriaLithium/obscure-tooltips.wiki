Resource Pack Directory: `assets/<modid>/tooltips/label/`

Label files define the additional line of text displayed beneath an item’s name. Using **providers**, labels can display the item’s rarity or custom text. If an item matches multiple label definitions, the one with the **highest priority** is applied.

For example, the following file will display the **rarity label** for **all items**:

```yaml
{
  "priority": 0,
  "provider": {
    "type": "obscure_tooltips:rarity"
  },
  "filter": {
    "type": "obscure_tooltips:always"
  }
}
```

<br>

1. Rarity Label Provider

2. Literal Label Provider

3. Translatable Label Provider