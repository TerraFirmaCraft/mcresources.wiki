A collection of helper functions for creating common vanilla advancement JSONs.

Usage:
```python
from mcresources import advancements
```

## Methods

<h4 id="inventory_changed"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/advancements.py#L57"><code>inventory_changed</code></a></h4>

```python
inventory_changed(*item_predicates: Json) -> Json
```

<h4 id="recipe_unlocked"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/advancements.py#L65"><code>recipe_unlocked</code></a></h4>

```python
recipe_unlocked(recipe: ResourceIdentifier) -> Json
```

<h4 id="enter_biome"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/advancements.py#L73"><code>enter_biome</code></a></h4>

```python
enter_biome(biome: ResourceIdentifier) -> Json
```

<h4 id="first_tick"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/advancements.py#L81"><code>first_tick</code></a></h4>

Granted when the player begins ticking in the world. Used for 'root' advancements.

```python
first_tick() -> Json
```

<h4 id="consume_item"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/advancements.py#L87"><code>consume_item</code></a></h4>

```python
consume_item(item: str) -> Json
```
