
Super key is the windows key.  
Basic key binding list used in this configuration:

- Open terminal (kitty) `super+q`
- Close a window `super+c`
- Exit hyprland `super+m`
- Toggle window to floating mode `super+b`
- Show clipboard history `super+v` (NOT toggle, it will spawn infinitely if you keep pressing it.)
- Lock the screen `super+shift+l`
- Reload configuration `super+shift+r`
- Screenshot selected region `super+shift+s`
- Screenshot the focused window `PrintScreen`
- Screenshot the focused monitor `super+PrintScreen`
- Full screen a window `super+f`
- File explorer `super+e`
- Reload waybar `super+alt+shift+g`
- Toggle notification center `super+shift+n`

Configuring keybinds is done by modifing `~/dotfiles/hypr/.config/hypr/conf/keybindings.conf`.

To bind a key to an action, the basic syntax is

```
bind = MODKEY, key, exec, command
```

For instance, if you want to bind `windows+x` to open zen-browser, you do:

```
bind = super, X, exec, zen-browser
```

If you have a keyboard that has music control keys or volume control keys, they are bind to :

```
binde = , XF86AudioRaiseVolume, exec, pactl set-sink-volume @DEFAULT_SINK@ +5%
binde = , XF86AudioLowerVolume, exec, pactl set-sink-volume @DEFAULT_SINK@ -5%
binde = , XF86AudioMut, exec, pactl set-sink-mute @DEFAULT_SINK@ toggle

# Media keys through playerctl
bindl = , XF86AudioPlay, exec, playerctl play-pause
bindl = , XF86AudioPrev, exec, playerctl previous
bindl = , XF86AudioNext, exec, playerctl next
```

Complete list for these kind of keys: [libxkbcommon/include/xkbcommon/xkbcommon-keysyms.h at master · xkbcommon/libxkbcommon](https://github.com/xkbcommon/libxkbcommon/blob/master/include/xkbcommon/xkbcommon-keysyms.h)

Here `bind[flag]` is a hyprland command to bind a key to an action. `e` is for repeat, and `l` is for lock, meaning the play-pause, previous and next buttons will lock until you release them. See more flags at [Binds#bind-flags – Hyprland Wiki](https://wiki.hypr.land/Configuring/Binds/#bind-flags).

