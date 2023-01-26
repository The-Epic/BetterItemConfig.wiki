**Quick Links**

* [Full Format](https://github.com/The-Epic/BetterItemConfig/wiki/Formatting/_edit#full-format)
* [Potion Format](https://github.com/The-Epic/BetterItemConfig/wiki/Formatting#potion-format)
* Lore Format
* Enchant format

# Full Format
```yaml
items:
  type: player_head
  name: Cool name
  amount: 1
  author: cool-name
  enchants:
    mending: 1
    sharpness: 1
  lore: 
    - Lore Line 1
    - Lore Line 2
  effects: 
    slowness:
      duration: 60 # seconds
      amplifier: 5
      ambient: false
      particles: false
      icon: false
      # The above 3 are only set on ItemFactory.DEFAULT.write() if they are false, can be added as either
  # OR
  effects:
    regeneration:
      upgraded: true # level 2
      extended: false # longer
      #ONLY ONE IS APPLICABLE, top is read first
  flags:
    - HIDE_ATTRIBUTES
  model-data: 23
  dye: "#ff1a11"
  texture: totally-real-texture
  pdc: 
    pluginName:key:
      type: STRING
      value: value1
      
```
Only `type` is required


# Potion Format

<table class="wikitable sortable jquery-tablesorter" style="text-align: center;" data-description="Potion NBT data">
<thead><tr>
<th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Potion
</th>
<th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Regular
</th>
<th class="headerSort headerSortUp" tabindex="0" role="columnheader button" title="Sort descending">Level II
</th>
<th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Extended +
</th></tr></thead><tbody>
<tbody>




















<tr>
<td>Uncraftable Potion
</td>
<td>anything except the below
</td>
<td>–
</td>
<td>–
</td></tr><tr>
<td>Water Bottle
</td>
<td><code>water</code>
</td>
<td>–
</td>
<td>–
</td></tr><tr>
<td>Mundane Potion
</td>
<td><code>mundane</code>
</td>
<td>–
</td>
<td>–
</td></tr><tr>
<td>Thick Potion
</td>
<td><code>thick</code>
</td>
<td>–
</td>
<td>–
</td></tr><tr>
<td>Awkward Potion
</td>
<td><code>awkward</code>
</td>
<td>–
</td>
<td>–
</td></tr><tr>
<td>Night Vision
</td>
<td><code>night_vision</code>
</td>
<td>–
</td>
<td><code>long_night_vision</code>
</td></tr><tr>
<td>Invisibility
</td>
<td><code>invisibility</code>
</td>
<td>–
</td>
<td><code>long_invisibility</code>
</td></tr><tr>
<td>Fire Resistance
</td>
<td><code>fire_resistance</code>
</td>
<td>–
</td>
<td><code>long_fire_resistance</code>
</td></tr><tr>
<td>Water Breathing
</td>
<td><code>water_breathing</code>
</td>
<td>–
</td>
<td><code>long_water_breathing</code>
</td></tr><tr>
<td>Weakness
</td>
<td><code>weakness</code>
</td>
<td>–
</td>
<td><code>long_weakness</code>
</td></tr><tr>
<td>Luck
</td>
<td><code>luck</code>
</td>
<td>–
</td>
<td>–
</td></tr><tr>
<td>Slow Falling
</td>
<td><code>slow_falling</code>
</td>
<td>–
</td>
<td><code>long_slow_falling</code>
</td></tr><tr>
<td>Harming
</td>
<td><code>harming</code>
</td>
<td><code>strong_harming</code>
</td>
<td>–
</td></tr><tr>
<td>Instant Health
</td>
<td><code>healing</code>
</td>
<td><code>strong_healing</code>
</td>
<td>–
</td></tr><tr>
<td>Leaping
</td>
<td><code>leaping</code>
</td>
<td><code>strong_leaping</code>
</td>
<td><code>long_leaping</code>
</td></tr><tr>
<td>Poison
</td>
<td><code>poison</code>
</td>
<td><code>strong_poison</code>
</td>
<td><code>long_poison</code>
</td></tr><tr>
<td>Regeneration
</td>
<td><code>regeneration</code>
</td>
<td><code>strong_regeneration</code>
</td>
<td><code>long_regeneration</code>
</td></tr><tr>
<td>Slowness
</td>
<td><code>slowness</code>
</td>
<td><code>strong_slowness</code>
</td>
<td><code>long_slowness</code>
</td></tr><tr>
<td>Strength
</td>
<td><code>strength</code>
</td>
<td><code>strong_strength</code>
</td>
<td><code>long_strength</code>
</td></tr><tr>
<td>Swiftness
</td>
<td><code>swiftness</code>
</td>
<td><code>strong_swiftness</code>
</td>
<td><code>long_swiftness</code>
</td></tr><tr>
<td>The Turtle Master
</td>
<td><code>turtle_master</code>
</td>
<td><code>strong_turtle_master</code>
</td>
<td><code>long_turtle_master</code>
</td></tr></tbody>