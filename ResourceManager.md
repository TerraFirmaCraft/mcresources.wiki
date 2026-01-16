This is the central class for generating resources to a specific domain (modid), and output path. It contains methods for generating
individual resource types and files. Refer to the documentation on each method for specifics.

Example Usage:
```python
from mcresources import ResourceManager

rm = ResourceManager('my_fancy_modid')
# resource generation here
rm.flush()  # call flush to finish any tag or lang files, see note below
```

<strong>Important:</strong> When generating files such as tags or lang, the `ResourceManager` does not create the files every time `.tag()` or `.lang()` is invoked. Rather, it collects all values from all invocations, until a call to `.flush()` is made, which then writes all tag and lang files together.

All resource generation methods take a `ResourceIdentifier` as the `name_parts. This is akin to a deconstructed `ResourceLocation` in Minecraft.
It accepts strings, or lists/tuples of strings, where sequences of strings are interpreted as `/` seperated parts, i.e.

```
rm.block(('foo', 'bar'))  # Creates the block `modid:foo/bar`
```

The namespace is assumed to be the same as the namespace of the `ResourceManager`, if omitted.

<h2 id="__init__"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L41">Constructor</a></h2>

Creates a new Resource Manager. This is the supplier for all resource creation calls.

```python
ResourceManager(self, domain: str = 'minecraft', resource_dir: str = 'src/main/resources', indent: int = 2, ensure_ascii: bool = False, default_language: str = 'en_us', on_error: Callable[[str, Exception], Any] = None)
```

- `domain: str` the domain / mod id for current resources.
- `indent: int` the indentation level for all generated json files
- `ensure_ascii: bool` The ensure_ascii passed to json.dump - if non-ascii characters should be replaced with escape sequences.

## Methods

<h4 id="flush"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L69"><code>flush</code></a></h4>

Flushes all buffered tags and lang files

```python
flush(self)
```

<h4 id="block"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L86"><code>block</code></a></h4>

Creates a new [`BlockContext`](./BlockContext) without creating any resource files.

```python
block(self, name_parts: ResourceIdentifier) -> BlockContext
```

<h4 id="item"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L92"><code>item</code></a></h4>

Creates a new [`ItemContext`](./ItemContext) without creating any resource files.`

```python
item(self, name_parts: ResourceIdentifier) -> ItemContext
```

<h4 id="blockstate"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L98"><code>blockstate</code></a></h4>

Creates a blockstate file

```python
blockstate(self, name_parts: ResourceIdentifier, model: str = None, variants: Dict[str, Json] = None, use_default_model: bool = True) -> BlockContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `model: str` the model, used if there are no variants. Defaults to 'domain:block/name/parts'
- `variants: Dict[str, Json]` the variants, as they would be present in json
- `use_default_model: bool` if a model is missing for a variant, should this populate the variant using the assumed model

<h4 id="blockstate_multipart"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L120"><code>blockstate_multipart</code></a></h4>

Creates a blockstate file, using the multipart model syntax

```python
blockstate_multipart(self, name_parts: ResourceIdentifier, *parts: Json) -> BlockContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `parts: Json` The parts. Each element can be a 2-element sequence of a 'when' and 'apply' json, or a single 'apply' json.

<h4 id="block_model"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L132"><code>block_model</code></a></h4>

Creates a block model file

```python
block_model(self, name_parts: ResourceIdentifier, textures: Dict[str, str] | Sequence[str] = None, parent: str | None = 'block/cube_all', elements: Json = None, no_textures: bool = False) -> BlockContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `textures: Dict[str, str] | Sequence[str]` the textures for the model. Defaults to 'domain:block/name/parts'
- `parent: str | None` the parent model. If none, it is omitted
- `elements: Json` elements of the model. Can be a single element, which will get expanded to a list of one element
- `no_textures: bool` If true, textures will be ignored.

<h4 id="custom_block_model"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L158"><code>custom_block_model</code></a></h4>

```python
custom_block_model(self, name_parts: ResourceIdentifier, loader: ResourceIdentifier, data: JsonObject) -> BlockContext
```

<h4 id="item_model"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L166"><code>item_model</code></a></h4>

Creates an item model file

```python
item_model(self, name_parts: ResourceIdentifier, *textures: Json, parent: ResourceIdentifier = 'item/generated', no_textures: bool = False, overrides: Any = None) -> ItemContext
```

- `name_parts: ResourceIdentifier` the resource location, including path elements.
- `textures: Json` the textures for the model. Defaults to 'domain:item/name/parts'
- `parent: ResourceIdentifier` the parent model.
- `no_textures: bool` if the textures element should be ignored
- `overrides: Any` overrides to add to the item model if present

<h4 id="custom_item_model"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L189"><code>custom_item_model</code></a></h4>

```python
custom_item_model(self, name_parts: ResourceIdentifier, loader: ResourceIdentifier, data: JsonObject) -> ItemContext
```

<h4 id="atlas"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L197"><code>atlas</code></a></h4>

```python
atlas(self, name_parts: ResourceIdentifier, *sources: Json)
```

<h4 id="crafting_shapeless"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L203"><code>crafting_shapeless</code></a></h4>

Creates a shapeless crafting recipe.

```python
crafting_shapeless(self, name_parts: ResourceIdentifier, ingredients: Json, result: Json, group: str = None, conditions: Json = None) -> RecipeContext
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `ingredients: Json` The ingredients.
- `result: Json` The result of crafting the recipe.
- `group: str` The group.
- `conditions: Json` Any conditions for the recipe to be enabled.

<h4 id="crafting_shaped"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L222"><code>crafting_shaped</code></a></h4>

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

<h4 id="recipe"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L244"><code>recipe</code></a></h4>

Creates a non-crafting recipe file, used for custom mod recipes using vanilla's data pack system

```python
recipe(self, name_parts: ResourceIdentifier, type_in: str | None, data_in: JsonObject, group: str | None = None, conditions: Json = None) -> RecipeContext
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `type_in: str | None` The type of the recipe.
- `data_in: JsonObject` Data required by the recipe, as present in json
- `group: str | None` The group.
- `conditions: Json` Any conditions for the recipe to be enabled.

<h4 id="data"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L262"><code>data</code></a></h4>

Creates a generic data file. Used for anything and everything under the sun.

```python
data(self, name_parts: ResourceIdentifier, data_in: JsonObject, root_domain: str = 'data', prefix_path: str = '')
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `data_in: JsonObject` Data to be inserted into the json
- `root_domain: str` The root location (either data or assets) to insert into
- `prefix_path: str` A prefix for the path to be inserted to. For example, `prefix_path = 'recipes'` and `name_parts = 'minecraft:foo'` will place data at `data/minecraft/recipes/foo/`

<h4 id="advancement"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L273"><code>advancement</code></a></h4>

Creates a generic advancement. Performs basic filling in of data types

```python
advancement(self, name_parts: ResourceIdentifier, display: Json = None, parent: str = None, criteria: Dict[str, Dict[str, Json]] = None, requirements: Sequence[Sequence[str]] = None, rewards: Dict[str, Json] = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `display: Json` The display data. Inserted as is.
- `parent: str` The parent advancement registry name
- `criteria: Dict[str, Dict[str, Json]]` The criteria for an advancement. Inserted as is.
- `requirements: Sequence[Sequence[str]]` The requirements. If None or 'or', the criteria names will in one list. If 'and', the criteria will each get their own sublist, which requires all of them to be achieved.
- `rewards: Dict[str, Json]` The rewards. Inserted as is.

<h4 id="block_loot"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L296"><code>block_loot</code></a></h4>

Creates a loot table for a block

```python
block_loot(self, name_parts: ResourceIdentifier, *loot_pools: Json) -> BlockContext
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `loot_pools: Json` Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.

<h4 id="entity_loot"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L305"><code>entity_loot</code></a></h4>

Creates a loot table for an entity.
Parameters are the same as [`ResourceManager#block_loot`](./ResourceManager#user-content-block_loot).

```python
entity_loot(self, name_parts: ResourceIdentifier, *loot_pools: Json)
```

<h4 id="loot"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L312"><code>loot</code></a></h4>

Creates a generic loot table.

```python
loot(self, name_parts: ResourceIdentifier, *loot_pools: Json, path: str, loot_type: str) -> ResourceLocation
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `loot_pools: Json` Loot pools. Each argument is interpreted as a single pool. Loot pools may be a single string (which will be expanded to a single default `minecraft:item` entry), or a dictionary, which will be expanded into either a single loot pool, or single loot entry based on context, or a sequence of loot entries, which will be expanded into a `minecraft:alternatives` loot entry, and loot pool.
- `path: str` The root loot table path.
- `loot_type: str` The type of the loot table.

<h4 id="lang"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L330"><code>lang</code></a></h4>

Adds lang entries to the `ResourceManager`. Note that this method does not create any resource files and requires a call to
[`ResourceManager#flush`](./ResourceManager#user-content-flush) to generate all language files.

```python
lang(self, *args: str | Sequence[str] | Dict[str, str], language: str = None)
```

- `args: str | Sequence[str] | Dict[str, str]` The lang entries. Can be paired key, value strings, or a dictionary of key -> value maps
- `language: str` The language key. Defaults to the default language supplied in the resource manager constructor

<h4 id="dimension"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L344"><code>dimension</code></a></h4>

```python
dimension(self, name_parts: ResourceIdentifier, dimension_type: ResourceIdentifier, generator: Json)
```

<h4 id="dimension_type"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L351"><code>dimension_type</code></a></h4>

```python
dimension_type(self, name_parts: ResourceIdentifier, fixed_time: int, has_skylight: bool, has_ceiling: bool, ultrawarm: bool, natural: bool, coordinate_scale: float, piglin_safe: bool, bed_works: bool, respawn_anchor_works: bool, has_raids: bool, min_y: int, height: int, logical_height: int, infiniburn: ResourceIdentifier, effects: ResourceIdentifier, ambient_light: float)
```

<h4 id="biome"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L372"><code>biome</code></a></h4>

Creates a biome, with all possible optional parameters filled in to the minimum required state. Parameters are exactly as they appear in the final biome.

```python
biome(self, name_parts: ResourceIdentifier, has_precipitation: bool = True, temperature: float = 0, temperature_modifier: str = None, downfall: float = 0.5, effects: Json = None, air_carvers: Sequence[str] = None, water_carvers: Sequence[str] = None, features: Sequence[Sequence[str]] = None, structures: Sequence[str] = None, spawners: Json = None, creature_spawn_probability: float = 0.5, spawn_costs: Json = None)
```

<h4 id="configured_carver"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L404"><code>configured_carver</code></a></h4>

Creates a configured carver file from a carver name and an optional config.

```python
configured_carver(self, name_parts: ResourceIdentifier, carver: ResourceIdentifier, config: Json = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements
- `carver: ResourceIdentifier` The resource location of the world carver to use
- `config: Json` The config JSON

<h4 id="configured_feature"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L413"><code>configured_feature</code></a></h4>

Creates a configured feature file from a feature name and an optional config.

```python
configured_feature(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements
- `feature: ResourceIdentifier` The resource location of the feature to use
- `config: Json` The config JSON

<h4 id="configured_structure_feature"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L422"><code>configured_structure_feature</code></a></h4>

Creates a configured structure feature file from a carver name and an optional config.

```python
configured_structure_feature(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements
- `feature: ResourceIdentifier` The resource location of the structure feature to use
- `config: Json` The config JSON

<h4 id="configured"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L431"><code>configured</code></a></h4>

```python
configured(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, config: Json = None, root: str = '')
```

<h4 id="placed_feature"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L435"><code>placed_feature</code></a></h4>

Creates a placed feature resource from a feature and a sequence of placements. Placements may be a resource location
identifying a placement modifier, which will be expanded as `{ type: "my_placement_modifier" }` or a pair of a resource location
and configuration data, or a raw JSON blob with a `type` field already included.


```python
placed_feature(self, name_parts: ResourceIdentifier, feature: ResourceIdentifier, *placements: ResourceLocation | Sequence[str] | str | Tuple[ResourceIdentifier, Json])
```

- `name_parts: ResourceIdentifier` The resource location, including path elements
- `feature: ResourceIdentifier` The resource location of the configured feature to use
- `placements: ResourceLocation | Sequence[str] | str | Tuple[ResourceIdentifier, Json]` A list of placements.

<h4 id="noise"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L454"><code>noise</code></a></h4>

```python
noise(self, name_parts: ResourceIdentifier, first_octave: float, *amplitudes: float)
```

<h4 id="noise_settings"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L461"><code>noise_settings</code></a></h4>

```python
noise_settings(self, name_parts: ResourceIdentifier, ore_veins_enabled: bool, noodle_caves_enabled: bool, legacy_random_source: bool, disable_mob_generation: bool, aquifers_enabled: bool, noise_caves_enabled: bool, default_block: Json, default_fluid: Json, sea_level: int, noise: Json, surface_rule: Json, structures: Json)
```

<h4 id="processor_list"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L478"><code>processor_list</code></a></h4>

```python
processor_list(self, name_parts: ResourceIdentifier, *processors: Json)
```

<h4 id="template_pool"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L484"><code>template_pool</code></a></h4>

```python
template_pool(self, name_parts: ResourceIdentifier, data: Json)
```

<h4 id="world_preset"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L488"><code>world_preset</code></a></h4>

Creates a world preset from the provided data.

```python
world_preset(self, name_parts: ResourceIdentifier, dimensions: Json, is_normal: bool = False)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `dimensions: Json` The world preset dimensions.
- `is_normal: bool` If `True`, then the world preset will be tagged as `minecraft:normal`

<h4 id="item_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L502"><code>item_tag</code></a></h4>

Specialization for [`#tag`](./ResourceManager#user-content-tag) for item tags.

```python
item_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="block_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L506"><code>block_tag</code></a></h4>

Specialization for [`#tag`](./ResourceManager#user-content-tag) for block tags.

```python
block_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="block_and_item_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L510"><code>block_and_item_tag</code></a></h4>

Calls both `.block_tag()` and `.item_tag()` with the same arguments.

```python
block_and_item_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="entity_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L515"><code>entity_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for entity tags.

```python
entity_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="fluid_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L519"><code>fluid_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for fluid tags

```python
fluid_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="dimension_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L523"><code>dimension_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for dimension tags

```python
dimension_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="dimension_type_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L527"><code>dimension_type_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for dimension type tags

```python
dimension_type_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="configured_carver_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L531"><code>configured_carver_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for configured carver tags

```python
configured_carver_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="configured_structure_feature_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L535"><code>configured_structure_feature_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for configured structure feature tags

```python
configured_structure_feature_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="configured_feature_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L539"><code>configured_feature_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for configured feature tags

```python
configured_feature_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="placed_feature_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L543"><code>placed_feature_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for placed feature tags

```python
placed_feature_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="biome_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L547"><code>biome_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for biome tags

```python
biome_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="world_preset_tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L551"><code>world_preset_tag</code></a></h4>

Specialization of [`#tag`](./ResourceManager#user-content-tag) for world preset tags

```python
world_preset_tag(self, name_parts: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

<h4 id="tag"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L555"><code>tag</code></a></h4>

Creates or appends to a tag entry

```python
tag(self, name_parts: ResourceIdentifier, root_domain: ResourceIdentifier, *values: ResourceLocation | Sequence[str] | str | JsonObject, replace: bool = None)
```

- `name_parts: ResourceIdentifier` The resource location, including path elements.
- `root_domain: ResourceIdentifier` The root domain of the tag. Should be 'blocks', 'items', 'fluids', or 'entity_types', or a world generation folder.
- `values: ResourceLocation | Sequence[str] | str | JsonObject` The resource location values for the tag. Can specify optional tags by suffixing with `?`, i.e. `'minecraft:foo?'`. Can also accept explicit optional tags via a dictionary with `id` and `required`.
- `replace: bool` If the tag should replace previous values

<h4 id="write"><a href="https://github.com/TerraFirmaCraft/mcresources/blob/main/mcresources/resource_manager.py#L577"><code>write</code></a></h4>

Writes data to a file, inserting an autogenerated comment and deletes None entries from the data

```python
write(self, path_parts: Sequence[str], data: Json)
```

- `path_parts: Sequence[str]` The path elements of the file
- `data: Json` The json data to write
