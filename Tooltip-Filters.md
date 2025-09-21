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

<br>

### 1. [Always Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/AlwaysFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:always"
}
```

### 2. [Never Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/NeverFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:never"
}
```

### 3. [All Of Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/AllOfFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:all_of",
  "terms": []
}
```

### 4. [Any Of Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/AnyOfFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:any_of",
  "terms": []
}
```

### 5. [None Of Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/NoneOfFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:none_of",
  "terms": []
}
```

### 6. [Item Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/ItemFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:item",
  "items": [
    "minecraft:apple",
    "#minecraft:planks"
  ]
}
```

### 7. [Mod Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/ModFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:mod",
  "mods": [
    "minecraft",
    "aquamirae"
  ]
}
```

### 8. [Enchantment Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/EnchantmentFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:enchantment",
  "any_enchantment": true,                # Optional
  "any_curse": true,                      # Optional
  "enchantments": [                       # Optional
    "Minecraft:fire_aspect"
  ]
}
```

### 9. [Rarity Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/RarityFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:rarity",
  "rarity": "epic"
}
```

### 10. [NBT Filter](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/filter/NbtFilter.kt)

```yaml
"filter": {
  "type": "obscure_tooltips:nbt",
  "nbt": "{test_tag:{sub_tag:1}}"
}
```