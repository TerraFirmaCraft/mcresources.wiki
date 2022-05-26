This is the central class for generating resources to a specific domain (modid), and output path. It contains methods for generating individual resource types and files. Refer to the documentation on each method for specifics.

Example Usage:
```python
from mcresources import ResourceManager

rm = ResourceManager('my_fancy_modid')
# resource generation here
rm.flush()  # call flush to finish any tag or lang files, see note below
```

<strong>Important:</strong> When generating files such as tags or lang, the `ResourceManager` does not create the files every time `.tag()` or `.lang()` is invoked. Rather, it collects all values from all invocations, until a call to `.flush()` is made, which then writes all tag and lang files together.

<h2 id="constructor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L33">Constructor</a></h4>

Creates a new Resource Manager. This is the supplier for all resource creation calls.

```python
ResourceManager(domain: str, resource_dir: Sequence[str], indent: int, default_language: str, on_error: Callable[[str, Exception], Any])
```

- `domain`: str: the domain / mod id for current resources.
- `indent`: int: the indentation level for all generated json files

## Methods

<h4 id="flush"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L58"><code>flush</code></a></h4>

Flushes all buffered tags and lang files

```python
flush()
```

<h4 id="block"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L75"><code>block</code></a></h4>

```python
block(name_parts: ResourceIdentifier) -> BlockContext
```

<h4 id="item"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L78"><code>item</code></a></h4>

```python
item(name_parts: ResourceIdentifier) -> ItemContext
```

<h4 id="blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L81"><code>blockstate</code></a></h4>

Creates a blockstate file

```python
blockstate(name_parts: ResourceIdentifier, model: str, variants: Dict[str, Json], use_default_model: bool) -> BlockContext
```

- `name_parts`: ResourceIdentifier: the resource location, including path elements.
- `model`: str: the model, used if there are no variants. Defaults to 'domain:block/name/parts'
- `variants`: Dict[str, Json]: the variants, as they would be present in json
- `use_default_model`: bool: if a model is missing for a variant, should this populate the variant using the assumed model

<h4 id="blockstate_multipart"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L103"><code>blockstate_multipart</code></a></h4>

Creates a blockstate file, using the multipart model syntax

```python
blockstate_multipart(name_parts: ResourceIdentifier, parts: Json) -> BlockContext
```

- `name_parts`: ResourceIdentifier: the resource location, including path elements.
- `parts`: Json: The parts. Each element can be a 2-element sequence of a 'when' and 'apply' json, or a single 'apply' json.

<h4 id="block_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L115"><code>block_model</code></a></h4>

Creates a block model file

```python
block_model(name_parts: ResourceIdentifier, textures: Dict[str, str] | Sequence[str], parent: str | None, elements: Json, no_textures: bool) -> BlockContext
```

- `name_parts`: ResourceIdentifier: the resource location, including path elements.
- `textures`: Dict[str, str] | Sequence[str]: the textures for the model. Defaults to 'domain:block/name/parts'
- `parent`: str | None: the parent model. If none, it is omitted
- `elements`: Json: elements of the model. Can be a single element, which will get expanded to a list of one element
- `no_textures`: bool: If true, textures will be ignored.

<h4 id="custom_block_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L141"><code>custom_block_model</code></a></h4>

```python
custom_block_model(name_parts: ResourceIdentifier, loader: ResourceIdentifier, data: Dict[str, Any]) -> BlockContext
```

<h4 id="item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L149"><code>item_model</code></a></h4>

Creates an item model file

```python
item_model(name_parts: ResourceIdentifier, textures: Json, parent: ResourceIdentifier, no_textures: bool) -> ItemContext
```

- `name_parts`: ResourceIdentifier: the resource location, including path elements.
- `textures`: Json: the textures for the model. Defaults to 'domain:item/name/parts'
- `parent`: ResourceIdentifier: the parent model.
- `no_textures`: bool: if the textures element should be ignored

<h4 id="custom_item_model"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L170"><code>custom_item_model</code></a></h4>

```python
custom_item_model(name_parts: ResourceIdentifier, loader: ResourceIdentifier, data: Dict[str, Any]) -> ItemContext
```

<h4 id="crafting_shapeless"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L178"><code>crafting_shapeless</code></a></h4>

Creates a shapeless crafting recipe.

```python
crafting_shapeless(name_parts: ResourceIdentifier, ingredients: Json, result: Json, group: str, conditions: Json) -> RecipeContext
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `ingredients`: Json: The ingredients.
- `result`: Json: The result of crafting the recipe.
- `group`: str: The group.
- `conditions`: Json: Any conditions for the recipe to be enabled.

<h4 id="crafting_shaped"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L197"><code>crafting_shaped</code></a></h4>

Creates a shaped crafting recipe.

```python
crafting_shaped(name_parts: ResourceIdentifier, pattern: Sequence[str], ingredients: Json, result: Json, group: str, conditions: Json) -> RecipeContext
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `pattern`: Sequence[str]: The pattern for the recipe.
- `ingredients`: Json: The ingredients, indexed by key in pattern.
- `result`: Json: The result of crafting the recipe.
- `group`: str: The group.
- `conditions`: Json: Any conditions for the recipe to be enabled.

<h4 id="recipe"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L218"><code>recipe</code></a></h4>

Creates a non-crafting recipe file, used for custom mod recipes using vanilla's data pack system

```python
recipe(name_parts: ResourceIdentifier, type_in: str, data_in: Dict[str, Any], group: str, conditions: Json) -> RecipeContext
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `type_in`: str: The type of the recipe.
- `data_in`: Dict[str, Any]: Data required by the recipe, as present in json
- `group`: str: The group.
- `conditions`: Json: Any conditions for the recipe to be enabled.

<h4 id="data"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L236"><code>data</code></a></h4>

Creates a generic data file. Used for anything and everything under the sun.

```python
data(name_parts: ResourceIdentifier, data_in: Dict[str, Any], root_domain: str)
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `data_in`: Dict[str, Any]: Data to be inserted into the json
- `root_domain`: str: The root location (either data or assets) to insert into

<h4 id="advancement"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L246"><code>advancement</code></a></h4>

Creates a generic advancement. Performs basic filling in of data types

```python
advancement(name_parts: ResourceIdentifier, display: Json, parent: str, criteria: Dict[str, Dict[str, Json]], requirements: Sequence[Sequence[str]], rewards: Dict[str, Json])
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `display`: Json: The display data. Inserted as is.
- `parent`: str: The parent advancement registry name
- `criteria`: Dict[str, Dict[str, Json]]: The criteria for an advancement. Inserted as is.
- `requirements`: Sequence[Sequence[str]]: The requirements. If None, will default to a list of all the requirements (OR'd together).
- `rewards`: Dict[str, Json]: The rewards. Inserted as is.

<h4 id="tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L267"><code>tag</code></a></h4>

Creates or appends to a tag entry

```python
tag(name_parts: ResourceIdentifier, root_domain: str, values: ResourceIdentifier, replace: bool)
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `root_domain`: str: The root domain of the tag. Should be 'blocks', 'items', 'fluids', or 'entity_types'
- `values`: ResourceIdentifier: The resource location values for the tag
- `replace`: bool: If the tag should replace previous values

<h4 id="item_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L288"><code>item_tag</code></a></h4>

Creates or appends to an item tag

```python
item_tag(name_parts: ResourceIdentifier, values: ResourceIdentifier, replace: bool)
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `values`: ResourceIdentifier: The resource location values for the tag
- `replace`: bool: If the tag should replace previous values

<h4 id="block_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L297"><code>block_tag</code></a></h4>

Creates or appends to a block tag

```python
block_tag(name_parts: ResourceIdentifier, values: ResourceIdentifier, replace: bool)
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `values`: ResourceIdentifier: The resource location values for the tag
- `replace`: bool: If the tag should replace previous values

<h4 id="entity_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L306"><code>entity_tag</code></a></h4>

Creates or appends to an entity tag

```python
entity_tag(name_parts: ResourceIdentifier, values: ResourceIdentifier, replace: bool)
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `values`: ResourceIdentifier: The resource location values for the tag
- `replace`: bool: If the tag should replace previous values

<h4 id="fluid_tag"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L315"><code>fluid_tag</code></a></h4>

Creates or appends to a fluid tag

```python
fluid_tag(name_parts: ResourceIdentifier, values: ResourceIdentifier, replace: bool)
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `values`: ResourceIdentifier: The resource location values for the tag
- `replace`: bool: If the tag should replace previous values

<h4 id="block_loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L324"><code>block_loot</code></a></h4>

Creates a loot table for a block

```python
block_loot(name_parts: ResourceIdentifier, loot_pools: Json) -> BlockContext
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `loot_pools`: Json: Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.

<h4 id="entity_loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L333"><code>entity_loot</code></a></h4>

Creates a loot table for an entity.
Parameters are the same as [`ResourceManager#block_loot`](./ResourceManager#user-content-block_loot).

```python
entity_loot(name_parts: ResourceIdentifier, loot_pools: Json)
```

<h4 id="loot"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L340"><code>loot</code></a></h4>

Creates a generic loot table.

```python
loot(name_parts: ResourceIdentifier, loot_pools: Json, path: str, loot_type: str) -> ResourceLocation
```

- `name_parts`: ResourceIdentifier: The resource location, including path elements.
- `loot_pools`: Json: Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.
- `path`: str: The root loot table path.
- `loot_type`: str: The type of the loot table.

<h4 id="lang"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L358"><code>lang</code></a></h4>



```python
lang(args: str | Sequence[str] | Dict[str, str], language: str)
```

- `args`: str | Sequence[str] | Dict[str, str]: The lang entries. Can be paired key, value strings, or a dictionary of key -> value maps
- `language`: str: The language key. Defaults to the default language supplied in the resource manager constructor

<h4 id="dimension"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L370"><code>dimension</code></a></h4>

```python
dimension(name_parts: ResourceIdentifier, dimension_type: ResourceIdentifier, generator: Json)
```

<h4 id="dimension_type"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L377"><code>dimension_type</code></a></h4>

```python
dimension_type(name_parts: ResourceIdentifier, fixed_time: int, has_skylight: bool, has_ceiling: bool, ultrawarm: bool, natural: bool, coordinate_scale: float, piglin_safe: bool, bed_works: bool, respawn_anchor_works: bool, has_raids: bool, min_y: int, height: int, logical_height: int, infiniburn: ResourceIdentifier, effects: ResourceIdentifier, ambient_light: float)
```

<h4 id="biome"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L398"><code>biome</code></a></h4>

Creates a biome, with all possible optional parameters filled in to the minimum required state. Parameters are exactly as they appear in the final biome.

```python
biome(name_parts: ResourceIdentifier, precipitation: str, category: str, temperature: float, temperature_modifier: str, downfall: float, effects: Json, air_carvers: Sequence[str] | None, water_carvers: Sequence[str] | None, features: Sequence[Sequence[str]], structures: Sequence[str], spawners: Json, player_spawn_friendly: bool, creature_spawn_probability: float, parent: str | None, spawn_costs: Json)
```

<h4 id="configured_carver"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L435"><code>configured_carver</code></a></h4>

```python
configured_carver(name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json)
```

<h4 id="configured_feature"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L438"><code>configured_feature</code></a></h4>

```python
configured_feature(name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json)
```

<h4 id="configured_structure_feature"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L441"><code>configured_structure_feature</code></a></h4>

```python
configured_structure_feature(name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json)
```

<h4 id="configured"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L444"><code>configured</code></a></h4>

```python
configured(name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json, root: str)
```

<h4 id="placed_feature"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L448"><code>placed_feature</code></a></h4>

```python
placed_feature(name_parts: ResourceIdentifier, feature: ResourceIdentifier, placements: ResourceLocation | Sequence[str] | str | Tuple[ResourceIdentifier])
```

<h4 id="noise"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L458"><code>noise</code></a></h4>

```python
noise(name_parts: ResourceIdentifier, first_octave: float, amplitudes: float)
```

<h4 id="noise_settings"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L465"><code>noise_settings</code></a></h4>

```python
noise_settings(name_parts: ResourceIdentifier, ore_veins_enabled: bool, noodle_caves_enabled: bool, legacy_random_source: bool, disable_mob_generation: bool, aquifers_enabled: bool, noise_caves_enabled: bool, default_block: Json, default_fluid: Json, sea_level: int, noise: Json, surface_rule: Json, structures: Json)
```

<h4 id="processor_list"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L482"><code>processor_list</code></a></h4>

```python
processor_list(name_parts: ResourceIdentifier, processors: Json)
```

<h4 id="template_pool"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L488"><code>template_pool</code></a></h4>

```python
template_pool(name_parts: ResourceIdentifier, data: Json)
```

<h4 id="write"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/resource_manager.py#L492"><code>write</code></a></h4>

Writes data to a file, inserting an autogenerated comment and deletes None entries from the data

```python
write(path_parts: Sequence[str], data: Json)
```

- `path_parts`: Sequence[str]: The path elements of the file
- `data`: Json: The json data to write
