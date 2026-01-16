A collection of helper functions for creating common vanilla advancement JSONs.

Usage:
```python
from mcresources import advancements
```

## Methods

<h4 id="inventory_changed"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/advancements.py#L53"><code>inventory_changed</code></a></h4>

```python
inventory_changed(item: Json, name: str = 'item_obtained') -> Json
```

<h4 id="inventory_changed_full"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/advancements.py#L58"><code>inventory_changed_full</code></a></h4>

```python
inventory_changed_full(*item_predicates: Json) -> Json
```

<h4 id="recipe_unlocked"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/advancements.py#L66"><code>recipe_unlocked</code></a></h4>

```python
recipe_unlocked(recipe: ResourceIdentifier) -> Json
```

<h4 id="enter_biome"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/advancements.py#L74"><code>enter_biome</code></a></h4>

```python
enter_biome(biome: ResourceIdentifier) -> Json
```

<h4 id="first_tick"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/advancements.py#L82"><code>first_tick</code></a></h4>

Granted when the player begins ticking in the world. Used for 'root' advancements.

```python
first_tick() -> Json
```

<h4 id="consume_item"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/advancements.py#L88"><code>consume_item</code></a></h4>

```python
consume_item(item: str) -> Json
```

<h4 id="item_use_on_block"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/advancements.py#L96"><code>item_use_on_block</code></a></h4>

```python
item_use_on_block(block: str, item: str, name: str = 'item_use_on_block_condition')
```
