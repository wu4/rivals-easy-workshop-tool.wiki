# Automatic rules
* `AG_SPRITE` and `AG_HURTBOX_SPRITE`: Can be overridden with `sprite` and `hurtbox_sprite` key-value pairs at root level, respectively.
* `AG_NUM_WINDOWS`: Can be overridden with a `num_windows` key-value pair at root level.
* `HG_WINDOW`: Can't be overridden. Nest hitboxes in windows to associate them.
* Hitbox count: Can't be overridden.
* Window IDs.
* Hitbox IDs. **Nested hitboxes are ordered after non-nested hitboxes.**

Refer to the transpiled GML for window and hitbox IDs.

# Key-value pairs
Key-value pairs are defined by a key, containing alphanumeric characters, and a value, containing a Lua expression, delineated by the operator `:`.
All key names are case-insensitive.
```
length: 6
```
## Omitted prefixes to variable names
Repetitive prefixes, e.g. "HG_", "AG_" and "AG_WINDOW_", have been omitted from keys. They are not required, and are not valid in this language.
### Example valid key names
| Key name | Transpiled result |
| -------- | ----------------- |
| length   | AG_WINDOW_LENGTH  |
| Lifetime | HG_LIFETIME       |
| CATEGORY | AG_CATEGORY       |

### Invalid key names (will transpile successfully, but will result in unexpected behavior)
| Key name           | Transpiled result (invalid) |
| ------------------ | --------------------------- |
| ag_window_length   | AG_WINDOW_AG_WINDOW_LENGTH  |
| HG_Lifetime        | HG_HG_LIFETIME              |
| AG_CATEGORY        | AG_AG_CATEGORY              |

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
Blocks are defined by indentation. Blocks must be started after a hitbox or window statement.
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
`jab.atk`
```
category: 2

> length: 2*3
  anim_frames: 2
  - lifetime: 2
    priority: 2

- lifetime: 3
  shape: 0
```

**Result:**

`jab.gml`
```
set_attack_value(AT_JAB, AG_SPRITE, sprite_get("jab"));
set_attack_value(AT_JAB, AG_HURTBOX_SPRITE, sprite_get("jab_hurt"));
set_attack_value(AT_JAB, AG_CATEGORY, 2);
set_attack_value(AT_JAB, AG_NUM_WINDOWS, 1);
set_num_hitboxes(AT_JAB, 2);

set_window_value(AT_JAB, 1, AG_WINDOW_LENGTH, 6);
set_window_value(AT_JAB, 1, AG_WINDOW_ANIM_FRAMES, 2);

set_hitbox_value(AT_JAB, 1, HG_LIFETIME, 3);
set_hitbox_value(AT_JAB, 1, HG_SHAPE, 0);

set_hitbox_value(AT_JAB, 2, HG_WINDOW, 1);
set_hitbox_value(AT_JAB, 2, HG_LIFETIME, 2);
set_hitbox_value(AT_JAB, 2, HG_PRIORITY, 2);

```