Contextual information about an item, used to simplify similar json calls

<h2 id="__init__"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/item_context.py#L12">Constructor</a></h2>

```python
ItemContext(self, rm: Any, res: ResourceLocation)
```

## Methods

<h4 id="with_item_model"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/item_context.py#L16"><code>with_item_model</code></a></h4>

Shortcut for [`ResourceManager#item_model`](./ResourceManager#user-content-item_model)

```python
with_item_model(self, *textures: Json, parent: str = 'item/generated', no_textures: bool = False, overrides: Any = None) -> ItemContext
```

- `textures: Json` the textures for the model. Defaults to 'domain:item/name/parts'
- `parent: str` the parent model.
- `no_textures: bool` if the textures element should be ignored
- `overrides: Any` overrides to add to the item model if present

<h4 id="with_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/item_context.py#L27"><code>with_tag</code></a></h4>

Shortcut for [`ResourceManager#item_tag`](./ResourceManager#user-content-item_tag)

```python
with_tag(self, tag_name_parts: Sequence[str] = None, replace: bool = None) -> ItemContext
```

- `tag_name_parts: Sequence[str]` The resource location for the tag
- `replace: bool` If the tag should replace previous values

<h4 id="with_lang"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/item_context.py#L39"><code>with_lang</code></a></h4>

Shortcut for [`ResourceManager#lang`](./ResourceManager#user-content-lang) with the item name

```python
with_lang(self, item_name: str, language: str | None = None) -> ItemContext
```
