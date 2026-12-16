# waybar pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [Waybar](https://github.com/Alexays/Waybar).

## Set up

```bash
pimp module install waybar
```

On every theme apply the module writes Waybar's `style.css` to `$XDG_CONFIG_HOME/waybar`, which defaults to `~/.config/waybar`, then sends Waybar SIGUSR2 so it reloads. The file replaces your own `style.css`; installing the module backs up the old one to `style.css.bkp`.

## Options

Set these in a style, for example in `base_style.yaml`:

```yaml
modules_styles:
    waybar:
        variant: split      # or solid, the default
        colorful: "no"      # or background, or foreground
```

`solid` draws one bar across the screen. `split` draws the left, center and right modules as separate floating boxes. `colorful` gives the system modules (audio, network, CPU and so on) a terminal color each, as background or as text.

The `solid` variant draws a bottom border when the style sets `borders_plus.outer.width` and `borders_plus.outer.color`.
