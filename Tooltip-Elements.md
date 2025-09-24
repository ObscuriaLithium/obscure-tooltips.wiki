# Panels

Resource Pack Directory: `assets/<modid>/tooltips/element/panel/`

Panels define the visual background of a tooltip and serve as the foundation for text and other elements.

### 1. [Blank Panel](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/panel/BlankPanel.java)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Color Rect Panel](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/panel/ColorRectPanel.java)

A rectangular panel with a border styled after the vanilla design. The gradient palette can be customized for both the panel surface and its border.

```yaml
{
  "type": "obscure_tooltips:color_rect",
  "background_palette": {
    "top_left": "#f0100010",
    "top_right": "#f0100010",
    "bottom_left": "#f0100010",
    "bottom_right": "#f0100010"
  },
  "border_palette": {
    "top_left": "#505000ff",
    "top_right": "#505000ff",
    "bottom_left": "#5028007f",
    "bottom_right": "#5028007f"
  }
}
```

<br>

# Frames

Resource Pack Directory: `assets/<modid>/tooltips/element/frame/`

### 1. [Blank Frame](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/frame/BlankFrame.java)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Nine Sliced Frame](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/frame/NineSlicedFrame.java)

```yaml
{
  "type": "obscure_tooltips:nine_sliced",
  "texture_sheet": "obscure_tooltips:textures/gui/golden_frame.png"
}
```

<br>

# Slots

Resource Pack Directory: `assets/<modid>/tooltips/element/slot/`

### 1. [Blank Slot](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/slot/BlankSlot.java)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Color Rect Slot](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/slot/ColorRectSlot.java)

```yaml
{
  "type": "obscure_tooltips:color_rect",
  "borders": "#30ffffff",
  "palette": {
    "top_left": "#20ffffff",
    "top_right": "#20ffffff",
    "bottom_left": "#20ffffff",
    "bottom_right": "#20ffffff"
  }
}
```

<br>

# Icons

Resource Pack Directory: `assets/<modid>/tooltips/element/icon/`

### 1. [Blank Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/icon/BlankIcon.java)

Renders nothing but prevents fallback to subsequent elements.

```yaml
{
  "type": "obscure_tooltips:blank"
}
```

### 2. [Static Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/icon/StaticIcon.java)

```yaml
{
  "type": "obscure_tooltips:static",
  "transform": {                     # Optional
    "offset": [ 0.0, 0.0, 0.0 ],     # Optional
    "scale": 1.0,                    # Optional
    "rotation": 0.0                  # Optional
  }
}
```

### 3. [Accent Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/icon/AccentIcon.java)

```yaml
{
  "type": "obscure_tooltips:accent",
  "transform": {                     # Optional
    "offset": [ 0.0, 0.0, 0.0 ],     # Optional
    "scale": 1.0,                    # Optional
    "rotation": 0.0                  # Optional
  }
}
```

### 4. [Accent Spin Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/icon/AccentSpinIcon.java)

```yaml
{
  "type": "obscure_tooltips:accent_spin",
  "transform": {                          # Optional
    "offset": [ 0.0, 0.0, 0.0 ],          # Optional
    "scale": 1.0,                         # Optional
    "rotation": 0.0                       # Optional
  }
}
```

### 5. [Accent Burst Icon](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/icon/AccentBurstIcon.java)

```yaml
{
  "type": "obscure_tooltips:accent_burst",
  "transform": {                           # Optional
    "offset": [ 0.0, 0.0, 0.0 ],           # Optional
    "scale": 1.0,                          # Optional
    "rotation": 0.0                        # Optional
  }
}
```

<br>

# Effects

Resource Pack Directory: `assets/<modid>/tooltips/element/effect/`

### 1. [Rim Light Effect](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/effect/RimLightEffect.java)

```yaml
{
  "type": "obscure_tooltips:rim_light",
  "outer_palette": {
    "top_left": "#30f00fff",
    "top_right": "#30f00fff",
    "bottom_left": "#30f00fff",
    "bottom_right": "#30f00fff"
  },
  "inner_palette": {
    "top_left": "#00ff00ff",
    "top_right": "#00ff00ff",
    "bottom_left": "#00ff00ff",
    "bottom_right": "#00ff00ff"
  }
}
```

### 2. [Ray Glow Effect](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/effect/RayGlowEffect.java)

```yaml
{
  "type": "obscure_tooltips:ray_glow",
  "primary_color": "#fff00fff",
  "secondary_color": "#ffff5e0f"
}
```

### 3. [Inward Particle Effect](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/effect/InwardParticleEffect.java)

```yaml
{
  "type": "obscure_tooltips:inward_particle",
  "particle": {
    "type": "obscure_tooltips:line",
    "center_color": "#80ff80ff",
    "edge_color": "#00aa40aa",
    "transform": {                              # Optional
      "offset": [ 0.0, 0.0, 0.0 ],              # Optional
      "scale": 1.0,                             # Optional
      "rotation": 0.0                           # Optional
    }
  }
}
```

### 4. [Icon Particle Effect](https://github.com/ObscuriaLithium/obscure-tooltips/blob/master/common/src/main/java/dev/obscuria/tooltips/client/element/effect/IconParticleEffect.java)

```yaml
{
  "type": "obscure_tooltips:icon_particle",
  "particle": {
    "type": "obscure_tooltips:texture",
    "texture": "obscure_tooltips:textures/gui/particle/star.png",
    "transform": {                                                # Optional
      "offset": [ -0.5, -0.5, 0.0 ],                              # Optional
      "scale": 1.5,                                               # Optional
      "rotation": 0.0                                             # Optional
    }
  }
}
```