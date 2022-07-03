This is the central class for generating resources to a specific domain (modid), and output path. It contains methods for generating individual resource types and files. Refer to the documentation on each method for specifics.

Example Usage:
```python
from mcresources import ResourceManager

rm = ResourceManager('my_fancy_modid')
# resource generation here
rm.flush()  # call flush to finish any tag or lang files, see note below
```

<strong>Important:</strong> When generating files such as tags or lang, the `ResourceManager` does not create the files every time `.tag()` or `.lang()` is invoked. Rather, it collects all values from all invocations, until a call to `.flush()` is made, which then writes all tag and lang files together.

<h2 id="__init__"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L33">Constructor</a></h2>

Creates a new Resource Manager. This is the supplier for all resource creation calls.

```python
ResourceManager(self, domain: str = 'minecraft', resource_dir: Sequence[str] = ('src', 'main', 'resources'), indent: int = 2, default_language: str = 'en_us', on_error: Callable[[str, Exception], Any] = None)
```

- `domain: str` the domain / mod id for current resources.
- `indent: int` the indentation level for all generated json files

## Methods

<h4 id="flush"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L58"><code>flush</code></a></h4>

Flushes all buffered tags and lang files

```python
flush(self)
```

<h4 id="block"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L75"><code>block</code></a></h4>

```python
block(self, name_parts: ResourceIdentifier) -> BlockContext
```

<h4 id="item"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L78"><code>item</code></a></h4>

```python
item(self, name_parts: ResourceIdentifier) -> ItemContext
```

<h4 id="blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L81"><code>blockstate</code></a></h4>

Creates a blockstate file

```python
blockstate(self, name_parts: ResourceIdentifier, model: str = None, variants: Dict[str, Json] = None, use_default_model: bool = True) -> BlockContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `model: str` the model, used if there are no variants. Defaults to 'domain:block/name/parts'
- `variants: Dict[str, Json]` the variants, as they would be present in json
- `use_default_model: bool` if a model is missing for a variant, should this populate the variant using the assumed model

<h4 id="blockstate_multipart"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L103"><code>blockstate_multipart</code></a></h4>

Creates a blockstate file, using the multipart model syntax

```python
blockstate_multipart(self, name_parts: ResourceIdentifier, *parts: Json) -> BlockContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `parts: Json` The parts. Each element can be a 2-element sequence of a 'when' and 'apply' json, or a single 'apply' json.

<h4 id="block_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L115"><code>block_model</code></a></h4>

Creates a block model file

```python
block_model(self, name_parts: ResourceIdentifier, textures: Dict[str, str] | Sequence[str] = None, parent: str | None = 'block/cube_all', elements: Json = None, no_textures: bool = False) -> BlockContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `textures: Dict[str, str] | Sequence[str]` the textures for the model. Defaults to 'domain:block/name/parts'
- `parent: str | None` the parent model. If none, it is omitted
- `elements: Json` elements of the model. Can be a single element, which will get expanded to a list of one element
- `no_textures: bool` If true, textures will be ignored.

<h4 id="custom_block_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L141"><code>custom_block_model</code></a></h4>

```python
custom_block_model(self, name_parts: ResourceIdentifier, loader: ResourceIdentifier, data: JsonObject) -> BlockContext
```

<h4 id="item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L149"><code>item_model</code></a></h4>

Creates an item model file

```python
item_model(self, name_parts: ResourceIdentifier, *textures: Json, parent: ResourceIdentifier = 'item/generated', no_textures: bool = False) -> ItemContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `textures: Json` the textures for the model. Defaults to 'domain:item/name/parts'
- `parent: ResourceIdentifier` the parent model.
- `no_textures: bool` if the textures element should be ignored

<h4 id="custom_item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L170"><code>custom_item_model</code></a></h4>

```python
custom_item_model(self, name_parts: ResourceIdentifier, loader: ResourceIdentifier, data: JsonObject) -> ItemContext
```

<h4 id="crafting_shapeless"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L178"><code>crafting_shapeless</code></a></h4>

Creates a shapeless crafting recipe.

```python
crafting_shapeless(self, name_parts: ResourceIdentifier, ingredients: Json, result: Json, group: str = None, conditions: Json = None) -> RecipeContext
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `ingredients: Json` The ingredients.
- `result: Json` The result of crafting the recipe.
- `group: str` The group.
- `conditions: Json` Any conditions for the recipe to be enabled.

<h4 id="crafting_shaped"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L197"><code>crafting_shaped</code></a></h4>

Creates a shaped crafting recipe.

```python
crafting_shaped(self, name_parts: ResourceIdentifier, pattern: Sequence[str], ingredients: Json, result: Json, group: str = None, conditions: Json = None) -> RecipeContext
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `pattern: Sequence[str]` The pattern for the recipe.
- `ingredients: Json` The ingredients, indexed by key in pattern.
- `result: Json` The result of crafting the recipe.
- `group: str` The group.
- `conditions: Json` Any conditions for the recipe to be enabled.

<h4 id="recipe"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L218"><code>recipe</code></a></h4>

Creates a non-crafting recipe file, used for custom mod recipes using vanilla's data pack system

```python
recipe(self, name_parts: ResourceIdentifier, type_in: str | None, data_in: JsonObject, group: str | None = None, conditions: Json = None) -> RecipeContext
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `type_in: str | None` The type of the recipe.
- `data_in: JsonObject` Data required by the recipe, as present in json
- `group: str | None` The group.
- `conditions: Json` Any conditions for the recipe to be enabled.

<h4 id="data"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L236"><code>data</code></a></h4>

Creates a generic data file. Used for anything and everything under the sun.

```python
data(self, name_parts: ResourceIdentifier, data_in: JsonObject, root_domain: str = 'data', prefix_path: str = '')
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `data_in: JsonObject` Data to be inserted into the json
- `root_domain: str` The root location (either data or assets) to insert into
- `prefix_path: str` A prefix for the path to be inserted to. For example, `prefix_path = 'recipes'` and `name_parts = 'minecraft:foo'` will place data at `data/minecraft/recipes/foo/`

<h4 id="advancement"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L247"><code>advancement</code></a></h4>

Creates a generic advancement. Performs basic filling in of data types

```python
advancement(self, name_parts: ResourceIdentifier, display: Json = None, parent: str = None, criteria: Dict[str, Dict[str, Json]] = None, requirements: Sequence[Sequence[str]] = None, rewards: Dict[str, Json] = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `display: Json` The display data. Inserted as is.
- `parent: str` The parent advancement registry name
- `criteria: Dict[str, Dict[str, Json]]` The criteria for an advancement. Inserted as is.
- `requirements: Sequence[Sequence[str]]` The requirements. If None, will default to a list of all the requirements (OR'd together).
- `rewards: Dict[str, Json]` The rewards. Inserted as is.

<h4 id="tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L268"><code>tag</code></a></h4>

Creates or appends to a tag entry

```python
tag(self, name_parts: ResourceIdentifier, root_domain: str, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `root_domain: str` The root domain of the tag. Should be 'blocks', 'items', 'fluids', or 'entity_types', or a world generation folder.
- `values: ResourceLocation | Sequence[str] | str | JsonObject` The resource location values for the tag. Can specify optional tags by suffixing with `?`, i.e. `'minecraft:foo?'`. Can also accept explicit optional tags via a dictionary with `id` and `required`.
- `replace: bool` If the tag should replace previous values

<h4 id="item_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L289"><code>item_tag</code></a></h4>

Creates or appends to an item tag
:param values:The resource location values for the tag. Can specify optional tags by suffixing with `?`, i.e. `'minecraft:foo?'`. Can also accept explicit optional tags via a dictionary with `id` and `required`.

```python
item_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `replace: bool` If the tag should replace previous values

<h4 id="block_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L298"><code>block_tag</code></a></h4>

Creates or appends to a block tag

```python
block_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `values: ResourceLocation | Sequence[str] | str | JsonObject` The resource location values for the tag. Can specify optional tags by suffixing with `?`, i.e. `'minecraft:foo?'`. Can also accept explicit optional tags via a dictionary with `id` and `required`.
- `replace: bool` If the tag should replace previous values

<h4 id="entity_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L307"><code>entity_tag</code></a></h4>

Creates or appends to an entity tag

```python
entity_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `values: ResourceLocation | Sequence[str] | str | JsonObject` The resource location values for the tag. Can specify optional tags by suffixing with `?`, i.e. `'minecraft:foo?'`. Can also accept explicit optional tags via a dictionary with `id` and `required`.
- `replace: bool` If the tag should replace previous values

<h4 id="fluid_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L316"><code>fluid_tag</code></a></h4>

Creates or appends to a fluid tag

```python
fluid_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `values: ResourceLocation | Sequence[str] | str | JsonObject` The resource location values for the tag. Can specify optional tags by suffixing with `?`, i.e. `'minecraft:foo?'`. Can also accept explicit optional tags via a dictionary with `id` and `required`.
- `replace: bool` If the tag should replace previous values

<h4 id="block_loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L325"><code>block_loot</code></a></h4>

Creates a loot table for a block

```python
block_loot(self, name_parts: ResourceIdentifier, *loot_pools: Json) -> BlockContext
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `loot_pools: Json` Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.

<h4 id="entity_loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L334"><code>entity_loot</code></a></h4>

Creates a loot table for an entity.
Parameters are the same as [`ResourceManager#block_loot`](./ResourceManager#user-content-block_loot).

```python
entity_loot(self, name_parts: ResourceIdentifier, *loot_pools: Json)
```

<h4 id="loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L341"><code>loot</code></a></h4>

Creates a generic loot table.

```python
loot(self, name_parts: ResourceIdentifier, *loot_pools: Json, path: str, loot_type: str) -> ResourceLocation
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `loot_pools: Json` Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.
- `path: str` The root loot table path.
- `loot_type: str` The type of the loot table.

<h4 id="lang"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L359"><code>lang</code></a></h4>



```python
lang(self, *args: str | Sequence[str] | Dict[str, str], language: str = None)
```

- `args: str | Sequence[str] | Dict[str, str]` The lang entries. Can be paired key, value strings, or a dictionary of key -> value maps
- `language: str` The language key. Defaults to the default language supplied in the resource manager constructor

<h4 id="dimension"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L371"><code>dimension</code></a></h4>

```python
dimension(self, name_parts: ResourceIdentifier, dimension_type: ResourceIdentifier, generator: Json)
```

<h4 id="dimension_type"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L378"><code>dimension_type</code></a></h4>

```python
dimension_type(self, name_parts: ResourceIdentifier, fixed_time: int, has_skylight: bool, has_ceiling: bool, ultrawarm: bool, natural: bool, coordinate_scale: float, piglin_safe: bool, bed_works: bool, respawn_anchor_works: bool, has_raids: bool, min_y: int, height: int, logical_height: int, infiniburn: ResourceIdentifier, effects: ResourceIdentifier, ambient_light: float)
```

<h4 id="biome"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L399"><code>biome</code></a></h4>

Creates a biome, with all possible optional parameters filled in to the minimum required state. Parameters are exactly as they appear in the final biome.

```python
biome(self, name_parts: ResourceIdentifier, precipitation: str = 'none', category: str = 'none', temperature: float = 0, temperature_modifier: str = 'none', downfall: float = 0.5, effects: Json = None, air_carvers: Sequence[str] | None = None, water_carvers: Sequence[str] | None = None, features: Sequence[Sequence[str]] = None, structures: Sequence[str] = None, spawners: Json = None, player_spawn_friendly: bool = True, creature_spawn_probability: float = 0.5, parent: str | None = None, spawn_costs: Json = None)
```

<h4 id="configured_carver"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L436"><code>configured_carver</code></a></h4>

```python
configured_carver(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json = None)
```

<h4 id="configured_feature"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L439"><code>configured_feature</code></a></h4>

```python
configured_feature(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json = None)
```

<h4 id="configured_structure_feature"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L442"><code>configured_structure_feature</code></a></h4>

```python
configured_structure_feature(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json = None)
```

<h4 id="configured"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L445"><code>configured</code></a></h4>

```python
configured(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json = None, root: str = '')
```

<h4 id="placed_feature"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L449"><code>placed_feature</code></a></h4>

```python
placed_feature(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, *placements: ResourceLocation | Sequence[str] | str | Tuple[ResourceIdentifier, Json])
```

<h4 id="noise"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L459"><code>noise</code></a></h4>

```python
noise(self, name_parts: ResourceIdentifier, first_octave: float, *amplitudes: float)
```

<h4 id="noise_settings"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L466"><code>noise_settings</code></a></h4>

```python
noise_settings(self, name_parts: ResourceIdentifier, ore_veins_enabled: bool, noodle_caves_enabled: bool, legacy_random_source: bool, disable_mob_generation: bool, aquifers_enabled: bool, noise_caves_enabled: bool, default_block: Json, default_fluid: Json, sea_level: int, noise: Json, surface_rule: Json, structures: Json)
```

<h4 id="processor_list"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L483"><code>processor_list</code></a></h4>

```python
processor_list(self, name_parts: ResourceIdentifier, *processors: Json)
```

<h4 id="template_pool"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L489"><code>template_pool</code></a></h4>

```python
template_pool(self, name_parts: ResourceIdentifier, data: Json)
```

<h4 id="write"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L493"><code>write</code></a></h4>

Writes data to a file, inserting an autogenerated comment and deletes None entries from the data

```python
write(self, path_parts: Sequence[str], data: Json)
```

- `path_parts: Sequence[str]` The path elements of the file
- `data: Json` The json data to write
