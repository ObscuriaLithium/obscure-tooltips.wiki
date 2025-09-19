Filters are not registered as separate files – instead, they are written inline wherever they are needed:

```yaml
"filter": {
  "type": "obscure_tooltips:always"
}
```

Although filter fields are not arrays, you can still combine multiple filters using the aggregate types `all_of`, `any_of`, and `none_of`:

```yaml
"filter": {
  "type": "obscure_tooltips:all_of",
  "terms": [
    {
      "type": "obscure_tooltips:<first_filter>"
    },
    {
      "type": "obscure_tooltips:<second_filter>"
    }
  ]
}
```

You can also nest aggregate filters inside one another to create more advanced filtering logic.