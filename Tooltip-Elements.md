# Panels

Resource Pack Directory: `assets/<modid>/tooltips/element/panel/`

Panels define the visual background of a tooltip and serve as the foundation for text and other elements.

### 1. [Blank Panel](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/panel/BlankPanel.kt)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Color Rect Panel](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/panel/ColorRectPanel.kt)

A rectangular panel with a border styled after the vanilla design. The gradient palette can be customized for both the panel surface and its border.

```yaml
{
  "type": "obscure_tooltips:color_rect",
  "background_palette": {
    "top_left": "#F0100010",
    "top_right": "#F0100010",
    "bottom_left": "#F0100010",
    "bottom_right": "#F0100010"
  },
  "border_palette": {
    "top_left": "#505000FF",
    "top_right": "#505000FF",
    "bottom_left": "#5028007F",
    "bottom_right": "#5028007F"
  }
}
```

<br>

# Frames

Resource Pack Directory: `assets/<modid>/tooltips/element/frame/`

### 1. [Blank Frame](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/frame/BlankFrame.kt)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Nine Sliced Frame](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/frame/NineSlicedFrame.kt)

```yaml
{
  "type": "obscure_tooltips:nine_sliced",
  "texture_sheet": "obscure_tooltips:textures/gui/golden_frame.png"
}
```

<br>

# Slots

Resource Pack Directory: `assets/<modid>/tooltips/element/slot/`

### 1. [Blank Slot](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/slot/BlankSlot.kt)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Color Rect Slot](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/slot/ColorRectSlot.kt)

```yaml
{
  "type": "obscure_tooltips:color_rect",
  "borders": "#30FFFFFF",
  "palette": {
    "top_left": "#20FFFFFF",
    "top_right": "#20FFFFFF",
    "bottom_left": "#20FFFFFF",
    "bottom_right": "#20FFFFFF"
  }
}
```

<br>

# Icons

Resource Pack Directory: `assets/<modid>/tooltips/element/icon/`

### 1. [Blank Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/icon/BlankIcon.kt)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Static Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/icon/StaticIcon.kt)

```yaml
{
  "type": "obscure_tooltips:static",
  "offset": [ 0.0, 0.0, 0.0 ],       # Optional
  "scale": 1.0                       # Optional
}
```

### 3. [Accent Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/icon/AccentIcon.kt)

```yaml
{
  "type": "obscure_tooltips:accent",
  "offset": [ 0.0, 0.0, 0.0 ],       # Optional
  "scale": 1.0                       # Optional
}
```

### 4. [Accent Spin Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/icon/AccentSpinIcon.kt)

```yaml
{
  "type": "obscure_tooltips:accent_spin",
  "offset": [ 0.0, 0.0, 0.0 ],       # Optional
  "scale": 1.0                       # Optional
}
```

### 5. [Accent Burst Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/icon/AccentBurstIcon.kt)

```yaml
{
  "type": "obscure_tooltips:accent_burst",
  "offset": [ 0.0, 0.0, 0.0 ],       # Optional
  "scale": 1.0                       # Optional
}
```

<br>

# Effects

Resource Pack Directory: `assets/<modid>/tooltips/element/effect/`

### 1. [Rim Light Effect](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/kotlin/dev/obscuria/tooltips/client/element/effect/RimLightEffect.kt)

```yaml
{
  "type": "obscure_tooltips:rim_light",
  "outer_palette": {
    "top_left": "#30F00FFF",
    "top_right": "#30F00FFF",
    "bottom_left": "#30F00FFF",
    "bottom_right": "#30F00FFF"
  },
  "inner_palette": {
    "top_left": "#00FF00FF",
    "top_right": "#00FF00FF",
    "bottom_left": "#00FF00FF",
    "bottom_right": "#00FF00FF"
  }
}
```