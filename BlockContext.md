Contextual information about a block, used to simplify similar json calls

<h2 id="__init__"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L12">Constructor</a></h2>

```python
BlockContext(self, rm: Any, res: ResourceLocation)
```

## Methods

<h4 id="with_blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L16"><code>with_blockstate</code></a></h4>

Shortcut for [`ResourceManager#blockstate`](./ResourceManager#user-content-blockstate)

```python
with_blockstate(self, model: str = None, variants: JsonObject = None, use_default_model: bool = True) -> BlockContext
```

- `model: str` the model, used if there are no variants. Defaults to 'domain:block/name/parts'
- `variants: JsonObject` the variants, as they would be present in json
- `use_default_model: bool` if a model is missing for a variant, should this populate the variant using the assumed model

<h4 id="with_blockstate_multipart"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L26"><code>with_blockstate_multipart</code></a></h4>

Shortcut for [`ResourceManager#blockstate_multipart`](./ResourceManager#user-content-blockstate_multipart)

```python
with_blockstate_multipart(self, *parts: Json) -> BlockContext
```

- `parts: Json` The parts. Each element can be a 2-element sequence of a 'when' and 'apply' json, or a single 'apply' json.

<h4 id="with_block_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L34"><code>with_block_model</code></a></h4>

Shortcut for [`ResourceManager#block_model`](./ResourceManager#user-content-block_model)

```python
with_block_model(self, textures: Dict[str, str] | str = None, parent: str | None = 'block/cube_all', elements: Json = None) -> BlockContext
```

- `textures: Dict[str, str] | str` the textures for the model. Defaults to 'domain:block/name/parts'
- `parent: str | None` the parent model. If none, it is omitted
- `elements: Json` elements of the model. Can be a single element, which will get expanded to a list of one element

<h4 id="with_block_loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L45"><code>with_block_loot</code></a></h4>

Shortcut for [`ResourceManager#block_loot`](./ResourceManager#user-content-block_loot)

```python
with_block_loot(self, *loot_pools: Json) -> BlockContext
```

- `loot_pools: Json` Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.

<h4 id="with_item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L53"><code>with_item_model</code></a></h4>

Shortcut for a block item model, which generates a model with a single parent reference to the block model of the same name.

```python
with_item_model(self, overrides: Any = None) -> BlockContext
```

<h4 id="with_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L60"><code>with_tag</code></a></h4>

Shortcut for [`ResourceManager#block_tag`](./ResourceManager#user-content-block_tag)

```python
with_tag(self, tag_name_parts: Sequence[str] = None, replace: bool = None) -> BlockContext
```

- `tag_name_parts: Sequence[str]` The resource location for the tag
- `replace: bool` If the tag should replace previous values

<h4 id="with_item_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L72"><code>with_item_tag</code></a></h4>

Shortcut for [`ResourceManager#item_tag`](./ResourceManager#user-content-item_tag). Creates an item tag, assuming this block has an identically named item.

```python
with_item_tag(self, tag_name_parts: ResourceIdentifier = None, replace: bool = None) -> BlockContext
```

- `tag_name_parts: ResourceIdentifier` The resource location for the tag.
- `replace: bool` If the tag should replace previous values

<h4 id="with_lang"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L84"><code>with_lang</code></a></h4>

Shortcut for [`ResourceManager#lang`](./ResourceManager#user-content-lang) using the block name

```python
with_lang(self, block_name: str, language: str | None = None) -> BlockContext
```

<h4 id="make_slab"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L91"><code>make_slab</code></a></h4>

Generates all blockstates and models required for a standard slab block

```python
make_slab(self, slab_suffix: str = '_slab', bottom_texture: str | None = None, side_texture: str | None = None, top_texture: str | None = None) -> BlockContext
```

<h4 id="make_stairs"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L113"><code>make_stairs</code></a></h4>

Generates all blockstates and models required for a standard stair block

```python
make_stairs(self, stair_suffix: str = '_stairs', bottom_texture: str | None = None, side_texture: str | None = None, top_texture: str | None = None) -> BlockContext
```

<h4 id="make_fence"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L137"><code>make_fence</code></a></h4>

Generates all blockstates and models required for a standard (wooden) fence

```python
make_fence(self, fence_suffix: str = '_fence', texture: str | None = None) -> BlockContext
```

<h4 id="make_fence_gate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L157"><code>make_fence_gate</code></a></h4>

Generates all blockstates and models required for a standard (wooden) fence gate

```python
make_fence_gate(self, gate_suffix: str = '_fence_gate', texture: str | None = None) -> BlockContext
```

<h4 id="make_wall"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L179"><code>make_wall</code></a></h4>

Generates all blockstates and models required for a standard (stone) wall

```python
make_wall(self, wall_suffix: str = '_wall', texture: str | None = None) -> BlockContext
```

<h4 id="make_door"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L201"><code>make_door</code></a></h4>

Generates all blockstates and models required for a standard door

```python
make_door(self, door_suffix: str = '_door', top_texture: str | None = None, bottom_texture: str | None = None) -> BlockContext
```

<h4 id="make_trapdoor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L225"><code>make_trapdoor</code></a></h4>

Generates all blockstates and models required for a standard trapdoor

```python
make_trapdoor(self, trapdoor_suffix: str = '_trapdoor', texture: str | None = None) -> BlockContext
```

<h4 id="make_button"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L245"><code>make_button</code></a></h4>

Generates all blockstates and models required for a standard button

```python
make_button(self, button_suffix: str = '_button', texture: str | None = None) -> BlockContext
```

<h4 id="make_pressure_plate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L264"><code>make_pressure_plate</code></a></h4>

Generates all blockstates and models required for a standard pressure plate

```python
make_pressure_plate(self, pressure_plate_suffix: str = '_pressure_plate', texture: str | None = None) -> BlockContext
```
