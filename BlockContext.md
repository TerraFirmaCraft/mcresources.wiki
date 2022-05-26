Contextual information about a block, used to simplify similar json calls

<h2 id="constructor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L16">Constructor</a></h4>

```python
BlockContext(res: ResourceLocation)
```

## Methods

<h4 id="with_blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L20"><code>with_blockstate</code></a></h4>

Shortcut for [`ResourceManager#blockstate`](./ResourceManager#user-content-blockstate)

```python
with_blockstate(model: str, variants: JsonObject, use_default_model: bool) -> BlockContext
```

- `model`: str: the model, used if there are no variants. Defaults to 'domain:block/name/parts'
- `variants`: JsonObject: the variants, as they would be present in json
- `use_default_model`: bool: if a model is missing for a variant, should this populate the variant using the assumed model

<h4 id="with_blockstate_multipart"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L30"><code>with_blockstate_multipart</code></a></h4>

Shortcut for [`ResourceManager#blockstate_multipart`](./ResourceManager#user-content-blockstate_multipart)

```python
with_blockstate_multipart(parts: Json) -> BlockContext
```

- `parts`: Json: The parts. Each element can be a 2-element sequence of a 'when' and 'apply' json, or a single 'apply' json.

<h4 id="with_block_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L38"><code>with_block_model</code></a></h4>

Shortcut for [`ResourceManager#block_model`](./ResourceManager#user-content-block_model)

```python
with_block_model(textures: Dict[str, str] | str, parent: str | None, elements: Json) -> BlockContext
```

- `textures`: Dict[str, str] | str: the textures for the model. Defaults to 'domain:block/name/parts'
- `parent`: str | None: the parent model. If none, it is omitted
- `elements`: Json: elements of the model. Can be a single element, which will get expanded to a list of one element

<h4 id="with_block_loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L49"><code>with_block_loot</code></a></h4>

Shortcut for [`ResourceManager#block_loot`](./ResourceManager#user-content-block_loot)

```python
with_block_loot(loot_pools: Json) -> BlockContext
```

- `loot_pools`: Json: Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.

<h4 id="with_item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L57"><code>with_item_model</code></a></h4>

Shortcut for a block item model, which generates a model with a single parent reference to the block model of the same name.

```python
with_item_model() -> BlockContext
```

<h4 id="with_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L64"><code>with_tag</code></a></h4>

Shortcut for [`ResourceManager#block_tag`](./ResourceManager#user-content-block_tag)

```python
with_tag(tag_name_parts: Sequence[str], replace: bool) -> BlockContext
```

- `tag_name_parts`: Sequence[str]: The resource location for the tag
- `replace`: bool: If the tag should replace previous values

<h4 id="with_lang"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L76"><code>with_lang</code></a></h4>

Shortcut for [`ResourceManager#lang`](./ResourceManager#user-content-lang) using the block name

```python
with_lang(block_name: str, language: str | None) -> BlockContext
```

<h4 id="make_slab"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L83"><code>make_slab</code></a></h4>

Generates all blockstates and models required for a standard slab block

```python
make_slab(slab_suffix: str, bottom_texture: str | None, side_texture: str | None, top_texture: str | None) -> BlockContext
```

<h4 id="make_stairs"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L105"><code>make_stairs</code></a></h4>

Generates all blockstates and models required for a standard stair block

```python
make_stairs(stair_suffix: str, bottom_texture: str | None, side_texture: str | None, top_texture: str | None) -> BlockContext
```

<h4 id="make_fence"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L129"><code>make_fence</code></a></h4>

Generates all blockstates and models required for a standard (wooden) fence

```python
make_fence(fence_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_fence_gate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L149"><code>make_fence_gate</code></a></h4>

Generates all blockstates and models required for a standard (wooden) fence gate

```python
make_fence_gate(gate_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_wall"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L171"><code>make_wall</code></a></h4>

Generates all blockstates and models required for a standard (stone) wall

```python
make_wall(wall_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_door"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L193"><code>make_door</code></a></h4>

Generates all blockstates and models required for a standard door

```python
make_door(door_suffix: str, top_texture: str | None, bottom_texture: str | None) -> BlockContext
```

<h4 id="make_trapdoor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L217"><code>make_trapdoor</code></a></h4>

Generates all blockstates and models required for a standard trapdoor

```python
make_trapdoor(trapdoor_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_button"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L237"><code>make_button</code></a></h4>

Generates all blockstates and models required for a standard button

```python
make_button(button_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_pressure_plate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L256"><code>make_pressure_plate</code></a></h4>

Generates all blockstates and models required for a standard pressure plate

```python
make_pressure_plate(pressure_plate_suffix: str, texture: str | None) -> BlockContext
```
