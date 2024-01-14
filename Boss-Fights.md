# Techniques

| Command<br>(\*not vanilla) | Description |
| --- | --- |
| Sprite AI | Predefined by the sprite:<ul><li>`Magmar`: Rolls, shoots in the air and it lands on the `active player`, shoots at the `active player`)</li><li>`Vigor`: Throws a boomerang at the `active player`</li><li>`FootKnight`: Charges at a random player</li></ul> |
| `Event`<br>Trigger based | <ul><li>On damage</li><li>On death</li><li>On talk\*</li></ul> |
| `Event`<br>HP Thresholds | E.g.<ul><li>Updates HP after receiving damage (first damage after passing the threshold triggers this event)</li><li>Multiple thresholds can be added</li></ul> |
| `Event`<br>Time based | E.g.<ul><li>Every X frames</li><li>Other events can reset the timer</li></ul> |
| `Action`<br>Casting spells | <ul><li>Source `entity`</li><li>Target…<ul><li>`entity`</li><li>`ON boy, dog if alive`</li></ul></li><li>Level</li><li>Formula<ul><li>Projectile (`Flash`, `Fireball`)</li><li>Animation (`Acid Rain`, `Crush`, `Drain`, `Double Drain`\*, `Sting`\*, `Lightning Storm`, `Explosion`, `Corrosion`, `Nitro`, `Slow Burn`, `Heat Wave`, `Storm`, `Plague`)</li><li>Debuff (`Confound`, `Disrupt`\*, `Stop`\*)</li><li>Heal (`Heal`, `One Up`\*, `Cure`\*, `Miracle Cure`\*, `Forcefield`\*)</li></ul></li></ul> |
| `Action`<br>Damage/Heal | <ul><li>Heal `entity` by `X` (E.g. `Magmar` + lava)</li><li>Damage `entity` by `Y` (E.g. `Thraxx` knock back)</li></ul> |
| `Action`<br>Spawn enemy | E.g.<ul><li>Spawn enemy (E.g. `Thraxx maggots`)</li><li>Spawn enemy with properties on death (E.g. `Viper Commander`, `Mungola puppets`, etc.)</li></ul> |
| `Action`<br>Projectiles | E.g.<ul><li>Straight (E.g. `Vigor audience` throwing trash)</li><li>Upwards (E.g. `Magmar`, when shooting in the air)</li></ul> |
| `Action`<br>Animate sprite | E.g.<ul><li>Talking (E.g. `Viper Commander`)</li><li>Casting (E.g. `Minitaur`, `Verminator`, etc.)</li></ul> |
| `Action`<br>Sprite flags | E.g.<ul><li>Invisible (E.g. `Salabog` diving)</li><li>Invincible (E.g. ^)</li><li>AI Inactive</li><li>No Clip\*</li></ul> |
| `Action`<br>Sprite attributes | E.g.<ul><li>HP (E.g. The mini boss `Monk` is a regular one with altered HP)</li><li>Falling height (E.g. `Thraxx maggots`)</li><li>Jump height (E.g. during the waterfall cutscene the boy flies up and down, briefly)</li><li>Face direction (E.g. `Vigor` checks if he is being attacked from behind)</li><li>Damage type (E.g. `Vigor` checks if he is being attacked by a weapon or spell)</li><li>Palette\*</li></ul> |
| `Action`<br>Forced movement | E.g.<ul><li>Walking to coordinate (E.g. `raptors`)</li><li>Teleporting to a coordinate</li><li>Arching jump (E.g. `Magmar` jumping into the lava)</li><li>Low arching jump (E.g. `Bad Boy owls` are being dragged to the podium)</li></ul> |
| Stacking sprites\* | E.g.<ul><li>Sprite_1 = Sprite_2 + [5px, 0px]</li><li>Updates the position every frame</li></ul> |
| Phases\* | E.g.<ul><li>Cast `X` in phase 1</li><li>Cast `Y`, `Z` in phase 2</li></ul> |

# Examples

| Boss<br>(\*not vanilla) | Description |
| --- | --- |
| Magmar | <ul><li>Sprite AI:<ul><li>Walking animation = Rolling (Has damage frames)</li><li>Shoots `projectiles` upwards, at the `active player`</li><li>Shoots `projectiles` at the `active player`</li></ul></li><li>On damage:<ul><li>Threshold 750 HP -> Cast `Heat Wave`</li><li>Threshold 500 HP -> Cast `Heat Wave`</li></ul></li><li>After `X` frames:<ul><li>Jump to lava + Heal self + Jump back</li></ul></li></ul> |