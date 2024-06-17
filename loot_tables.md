Common functions for creating loot table related objects, such as loot conditions, functions, or loot pools.

Usage:
```python
from mcresources import loot_tables
```

## Methods

<h4 id="pool"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L21"><code>pool</code></a></h4>

```python
pool(*entries: Json, conditions: Json = None, functions: Json = None, rolls: int = 1, bonus_rolls: int | None = None) -> JsonObject
```

<h4 id="alternatives"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L31"><code>alternatives</code></a></h4>

```python
alternatives(*entries: Json, conditions: Json = None, functions: Json = None) -> JsonObject
```

<h4 id="all_of"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L42"><code>all_of</code></a></h4>

```python
all_of(*terms: Json) -> Json
```

<h4 id="any_of"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L48"><code>any_of</code></a></h4>

```python
any_of(*terms: Json) -> Json
```

<h4 id="inverted"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L54"><code>inverted</code></a></h4>

```python
inverted(term: Json) -> Json
```

<h4 id="random_chance"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L62"><code>random_chance</code></a></h4>

```python
random_chance(chance: float) -> Json
```

<h4 id="block_state_property"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L68"><code>block_state_property</code></a></h4>

Accepts a block like 'minecraft:grass[snowy=true]', or a dictionary with 'Name' and 'Properties' entries

```python
block_state_property(data: Json) -> Json
```

<h4 id="match_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L79"><code>match_tag</code></a></h4>

```python
match_tag(tag: str) -> Json
```

<h4 id="silk_touch"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L85"><code>silk_touch</code></a></h4>

```python
silk_touch() -> Json
```

<h4 id="fortune_table"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L96"><code>fortune_table</code></a></h4>

```python
fortune_table(chances: Sequence[float]) -> Json
```

<h4 id="survives_explosion"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L103"><code>survives_explosion</code></a></h4>

```python
survives_explosion() -> Json
```

<h4 id="set_count"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L109"><code>set_count</code></a></h4>

`minecraft:set_count` function

```python
set_count(min_inclusive: int = 1, max_inclusive: int = -1) -> JsonObject
```

<h4 id="fortune_bonus"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L120"><code>fortune_bonus</code></a></h4>

`minecraft:apply_bonus` function with the fortune enchantment, with a uniform bonus count

```python
fortune_bonus(multiplier: int = 1) -> JsonObject
```

- `multiplier: int` the bonusMultiplier

<h4 id="explosion_decay"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L133"><code>explosion_decay</code></a></h4>

```python
explosion_decay() -> JsonObject
```

<h4 id="copy_block_entity_name"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L138"><code>copy_block_entity_name</code></a></h4>

```python
copy_block_entity_name() -> JsonObject
```

<h4 id="copy_block_entity_nbt"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/loot_tables.py#L144"><code>copy_block_entity_nbt</code></a></h4>

```python
copy_block_entity_nbt() -> JsonObject
```
