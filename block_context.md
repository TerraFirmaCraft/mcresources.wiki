# BlockContext

Contextual information about a block, used to simplify similar json calls

#### Constructor

```
BlockContext(res: ResourceLocation)
```

<h4 id="with_blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L20"><code>with_blockstate</code></a></h4>

Shortcut for ResourceManager#blockstate

```
with_blockstate(model: str, variants: JsonObject, use_default_model: bool) -> BlockContext
```

<h4 id="with_blockstate_multipart"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L27"><code>with_blockstate_multipart</code></a></h4>

Shortcut for ResourceManager#blockstate_multipart

```
with_blockstate_multipart(parts: Json) -> BlockContext
```

<h4 id="with_block_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L34"><code>with_block_model</code></a></h4>

Shortcut for ResourceManager#block_model

```
with_block_model(textures: Dict[str, str] | str, parent: str | None, elements: Json) -> BlockContext
```

<h4 id="with_block_loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L41"><code>with_block_loot</code></a></h4>

Shortcut for ResourceManager#block_loot

```
with_block_loot(loot_pools: Json) -> BlockContext
```

<h4 id="with_item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L48"><code>with_item_model</code></a></h4>

Shortcut for a block item model, which generates a model with a single parent reference to the block model of the same name

```
with_item_model() -> BlockContext
```

<h4 id="with_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L55"><code>with_tag</code></a></h4>

Shortcut for ResourceManager#block_tag

```
with_tag(tag_name_parts: Sequence[str], replace: bool) -> BlockContext
```

<h4 id="with_lang"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L65"><code>with_lang</code></a></h4>

Shortcut for ResourceManager#lang using the block name

```
with_lang(block_name: str, language: str | None) -> BlockContext
```

<h4 id="make_slab"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L72"><code>make_slab</code></a></h4>

Generates all blockstates and models required for a standard slab block

```
make_slab(slab_suffix: str, bottom_texture: str | None, side_texture: str | None, top_texture: str | None) -> BlockContext
```

<h4 id="make_stairs"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L94"><code>make_stairs</code></a></h4>

Generates all blockstates and models required for a standard stair block

```
make_stairs(stair_suffix: str, bottom_texture: str | None, side_texture: str | None, top_texture: str | None) -> BlockContext
```

<h4 id="make_fence"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L118"><code>make_fence</code></a></h4>

Generates all blockstates and models required for a standard (wooden) fence

```
make_fence(fence_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_fence_gate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L138"><code>make_fence_gate</code></a></h4>

Generates all blockstates and models required for a standard (wooden) fence gate

```
make_fence_gate(gate_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_wall"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L160"><code>make_wall</code></a></h4>

Generates all blockstates and models required for a standard (stone) wall

```
make_wall(wall_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_door"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L182"><code>make_door</code></a></h4>

Generates all blockstates and models required for a standard door

```
make_door(door_suffix: str, top_texture: str | None, bottom_texture: str | None) -> BlockContext
```

<h4 id="make_trapdoor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L206"><code>make_trapdoor</code></a></h4>

Generates all blockstates and models required for a standard trapdoor

```
make_trapdoor(trapdoor_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_button"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L226"><code>make_button</code></a></h4>

Generates all blockstates and models required for a standard button

```
make_button(button_suffix: str, texture: str | None) -> BlockContext
```

<h4 id="make_pressure_plate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_context.py#L245"><code>make_pressure_plate</code></a></h4>

Generates all blockstates and models required for a standard pressure plate

```
make_pressure_plate(pressure_plate_suffix: str, texture: str | None) -> BlockContext
```
