Contextual information about a recipe, used to simplify similar json calls

<h2 id="constructor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/recipe_context.py#L14">Constructor</a></h4>

```python
RecipeContext(res: ResourceLocation)
```

## Methods

<h4 id="with_advancement"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/recipe_context.py#L18"><code>with_advancement</code></a></h4>

Shortcut to [`ResourceManager#advancement`](./ResourceManager#user-content-advancement), with a standard recipe advancement

```python
with_advancement(unlock_item: Json, parent: str) -> RecipeContext
```

- `unlock_item`: Json: The item required to unlock the recipe. Uses the `minecraft:inventory_changed` trigger
- `parent`: str: the parent advancement
