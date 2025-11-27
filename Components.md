In the item configuration file, there is a section called `components`, which represents the vanilla item components. Its format is too complex to be edited via commands, so you need to edit it directly in the file.

**Note**: To edit files when server is running, you should first set `fs_lock` to false in config.yml

To know more about item components, see [here](https://minecraft.wiki/w/Data_component_format)

## Example Config(Also all supported components)

```yaml
components:
  banner_patterns:
    layer_1:
      color: black
      pattern: base
    layer_2:
      color: yellow
      pattern: creeper
  base_color: "white"
  blocks_attacks:
    block_delay_seconds: 0
    block_sound: "entity.player.death"
    bypassed_by: "#is_explosion"
    damage_reductions:
      reduction_1:
        base: 1
        factor: 1
        horizontal_blocking_angle: 30
        type:
        - "#is_fall"
        - "on_fire"
    disable_cooldown_scale: 10
    disabled_sound: "entity.player.death"
    item_damage:
      base: 10
      factor: 10
      threshold: 10
  break_sound: "entity.player.death"
  consumable:
    animation: eat
    consume_seconds: 1.6
    has_consume_particles: true
    on_consume_effects:
      effect_1:
        type: "apply_effects"
        effects:
          effect_1:
            id: "speed"
            amplifier: 1
            duration: 100
            probability: 0.8
          effect_2:
            id: "strength"
            amplifier: 10
            duration: 100
            probability: 1
      effect_2:
        type: "clear_all_effects"
  can_place_on:
    - grass_block
    - stone
  can_break:
    - stone
  damage_resistance: "in_fire"
  death_protection:
    death_effects:
      effect_1:
        type: "apply_effects"
        effects:
          speed_boost:
            id: "speed"
            amplifier: 1
            duration: 300
            probability: 0.7
          regeneration_boost:
            id: "regeneration"
            amplifier: 2
            duration: 400
            probability: 0.5
      effect_2:
        type: "clear_all_effects"
      effect_3:
        type: "play_sound"
        sound: "entity.player.burp"
      effect_4:
        type: "remove_effects"
        effects:
          - "speed"
          - "strength"
      effect_5:
        type: "teleport_randomly"
        diameter: 20.0
  dyed_color: "255,255,255"
  enchantable: 5
  enchantment_glint_override: true
  equippable:
    slot: chest
    allowed_entites:
    - player
    asset_id: "grass_block"
    camera_overlay: "example:example"
    damage_on_hurt: true
    equip_sound: "entity.player.death"
    swappable: true
    can_be_sheared: true
    shearing_sound: minecraft:item.shears.snip
  food:
    can_always_eat: true
    nutrition: 10
    saturation: 10
  glider: true
  instrument:
    description: "<red>test"
    sound_event:
      sound_id: "entity.player.death"
      range: 5
    range: 4
    use_duration: 0.01
  jukebox_playable: minecraft:pigstep
  kinetic_weapon:
    delay_ticks: 0
    forward_movement: 0.0
    damage_multiplier: 1.0
    sound: minecraft:item.spear.use
    hit_sound: minecraft:item.spear.hit
    contact_cooldown_ticks: 10
  lodestone_tracker:
    tracked: false
    target:
      dimension: world
      pos:
      - 0.0
      - 0.0
      - 0.0
  intangible_projectile: true
  max_damage: 500
  max_stack_size: 1
  minimum_attack_charge: 1.0
  ominous_bottle_amplifier: 1
  piercing_weapon:
    sound: minecraft:item.spear.use
    hit_sound: minecraft:item.spear.hit
    deals_knockback: true
    dismounts: false
  potion_contents:
    custom_color: "255,255,255"
    custom_name: harming
    potion: awkward
    custom_effects:
    - id: instant_damage
      amplifier: 1
      duration: 100
      ambient: false
      show_particles: false
      show_icon: false
    - id: poison
      amplifier: 1
      duration: 100
      ambient: false
      show_particles: false
      show_icon: false
  potion_duration_scale: 10.5
  profile: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYTRkODE2YTQ3NWIzZjMxM2I2MjBkNjViZjkzNTg5MzFiNDZhZjljOGY0ZTdjOWFlNjQ3MDg4ODBiZWE2YmUifX19"
  provides_banner_patterns: "globe"
  provides_trim_material: "gold"
  rarity: epic
  repairable:
    items:
    - "short_grass"
    - "stone"
  repair_cost: 1
  stored_enchantments:
    sharpness: 5
    smite: 5
  swing_animation:
    type: none
    duration: 6
  tool:
    damage_per_block: 5
    default_mining_speed: 5
    rules:
    - blocks: "minecraft:stone"
      speed: 2.0
      correct_for_drops: true
    - blocks:
        - "minecraft:dirt"
        - "minecraft:gravel"
      speed: 120
      correct_for_drops: false
    - blocks: "minecraft:diamond_ore"
      speed: 3.0
      correct_for_drops: true
  tooltip_display:
    hide_tooltip: true
    hidden_components:
    - trim
    - rarity
  tooltip_style: "example:example"
  trim:
    material: diamond
    pattern: bolt
  use_cooldown:
    seconds: 5
    cooldown_group: "example:example"
  use_effects:
    can_sprint: false
    interact_vibrations: true
    speed_multiplier: 0.2
  use_remainder: "rpgitem-id"
  weapon:
    disable_blocking_for_seconds: 10
    item_damage_per_attack: 10
```

There are only a few sections in the above configuration file that need explanation:
* `profile`: You can use both player name and Base64 code. Like `profile: "Steve"`, `profile: "ey....."`
* `dyed_color`: Use rgb format string as color
* `max_damage` and `max_stack_size`: Item can't both have `max_damage` and `max_stack_size`(>1) components, if you set `max_damage`, you can't add `max_stack_size` or it must be `1`, if you set `max_stack_size`, you can't add `max_damage`, regardless of its value.
* `effect_1`,`layer_1`: These are section keys, you don't have to name them effect_x or layer_x, just what you want, as long as they are not duplicated.
* Unset components:

  Some components are on item by default, like equippable on chestplate, if you want to unset it(make it not equippable), set the section like this:

  ```yaml
  equippable:
    unset: true
  hide_tooltip:
    unset: true
  ```

  This method is applicable to all components.