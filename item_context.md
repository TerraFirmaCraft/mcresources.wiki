# ItemContext

Contextual information about an item, used to simplify similar json calls

#### Constructor

```
ItemContext(res: ResourceLocation)
```

<h4 id="with_item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/item_context.py#L20"><code>with_item_model</code></a></h4>

Shortcut for [`ResourceManager#item_model`](./user-content-resource_manager.md#item_model)

```
with_item_model(textures: Json, parent: str, no_textures: bool) -> ItemContext
```

<h4 id="with_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/item_context.py#L27"><code>with_tag</code></a></h4>

Shortcut for [`ResourceManager#item_tag`](./user-content-resource_manager.md#item_tag)

```
with_tag(tag_name_parts: Sequence[str], replace: bool) -> ItemContext
```

<h4 id="with_lang"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/item_context.py#L37"><code>with_lang</code></a></h4>

Shortcut for `ResourceManager#lang` with the item name

```
with_lang(item_name: str, language: str | None) -> ItemContext
```
