# Key-value pairs
Key-value pairs are defined by a key, containing alphanumeric characters, and a value, containing a Lua expression, delineated by the operator `:`.
All key names are case-insensitive.
```
length: 6
```
## Omitted prefixes to variable names
All key names have repetitive prefixes, e.g. "HG_", "AG_" and "AG_WINDOW_", omitted. They are not required, and are not valid in this language.
### Valid key-value pairs

### Invalid key-value pairs
```
> 
```
## Hitbox value shortcuts

In hitbox blocks, there are some shortcuts for better readability/typing:
| Shortcut | Full name             | Rivals GML equivalent    |
| -------- | --------------------- | ------------------------ |
| type     | hitbox_type           | HG_HITBOX_TYPE           |
| x        | hitbox_x              | HG_HITBOX_X              |
| y        | hitbox_y              | HG_HITBOX_Y              |
| w        | width                 | HG_WIDTH                 |
| h        | height                | HG_HEIGHT                |
| bkb      | base_knockback        | HG_BASE_KNOCKBACK        |
| kbg      | knockback_scaling     | HG_KNOCKBACK_SCALING     |
| dmg      | damage                | HG_DAMAGE                |
| vfx      | visual_effect         | HG_VISUAL_EFFECT         |
| sfx      | hit_sfx               | HG_HIT_SFX               |
| group    | hitbox_group          | HG_HITBOX_GROUP          |
| frame    | window_creation_frame | HG_WINDOW_CREATION_FRAME |



# Blocks
Blocks are defined by indentation. Blocks can only be started after a hitbox or window statement.
## Windows
Windows are defined by the operator `>`, followed by a space. A key-value pair must follow the statement.
```
> length: 6
  anim_frames: 2
```

## Hitboxes
Hitboxes are defined by the operator `-`, followed by a space. A key-value pair must follow the statement.
```
- lifetime: 3
  x: 25
  y: -50
  w: 30
  h: 40
```

Hitboxes are nested within windows to associate them:
```
> length: 6
  anim_frames: 2
  - lifetime: 3
    x: 25
    y: -50
    w: 30
    h: 40
```

# Example
`test.atk:`
```
category: 2

> length: 2*3
  anim_frames: 2
  - lifetime: 2
    priority: 2

- lifetime: 3
  shape: 0
```
`test.gml:`
```
set_attack_value(AT_TEST, AG_SPRITE, sprite_get("test"));
set_attack_value(AT_TEST, AG_HURTBOX_SPRITE, sprite_get("test_hurt"));
set_attack_value(AT_TEST, AG_CATEGORY, 2);
set_attack_value(AT_TEST, AG_NUM_WINDOWS, 1);
set_num_hitboxes(AT_TEST, 2);

set_window_value(AT_TEST, 1, AG_WINDOW_LENGTH, 6);
set_window_value(AT_TEST, 1, AG_WINDOW_ANIM_FRAMES, 2);

set_hitbox_value(AT_TEST, 1, HG_LIFETIME, 3);
set_hitbox_value(AT_TEST, 1, HG_SHAPE, 0);

set_hitbox_value(AT_TEST, 2, HG_WINDOW, 1);
set_hitbox_value(AT_TEST, 2, HG_LIFETIME, 2);
set_hitbox_value(AT_TEST, 2, HG_PRIORITY, 2);
```