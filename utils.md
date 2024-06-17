## Methods

<h4 id="clean_generated_resources"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L20"><code>clean_generated_resources</code></a></h4>

Recursively removes all files generated using by mcresources, as identified by the inserted comment.
Removes empty directories

```python
clean_generated_resources(path: str = 'src/main/resources')
```

- `path: str` the initial path to search through

<h4 id="del_none"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L46"><code>del_none</code></a></h4>

```python
del_none(data_in: Json) -> Json
```

<h4 id="write"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L58"><code>write</code></a></h4>

Writes json to a file.

```python
write(path_parts: Sequence[str], data: Json, indent: int = 2, ensure_ascii: bool = False, on_error: Callable[[str, Exception], Any] = None) -> Any
```

- `path_parts: Sequence[str]` The path elements of the file
- `data: Json` The data to write
- `indent: int` The indent level for the json output
- `ensure_ascii: bool` The ensure_ascii passed to json.dump - if non-ascii characters should be replaced with escape sequences.
- `on_error: Callable[[str, Exception], Any]` A consumer of a file name and error if one occurs

*Returns:* `Any` 0 if the file was new, 1 if the file was modified, 2 if the file was not modified, 3 if an error occurred

<h4 id="resource_location"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L86"><code>resource_location</code></a></h4>

Parses a ResourceLocation from a series of elements. Can accept:
- A ResourceLocation, return it
- A Sequence[str], representing a '/' joined resource path.
- A 'domain:path' representing a domain specification
Then either a single element, or an optional domain followed by data element.
If a domain is present in the data, the first optional domain is ignored.
If no domain is present, the `minecraft` domain is inferred.

```python
resource_location(*elements: ResourceIdentifier) -> ResourceLocation
```

<h4 id="str_path"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L113"><code>str_path</code></a></h4>

```python
str_path(data_in: Sequence[str]) -> List[str]
```

<h4 id="domain_path_parts"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L123"><code>domain_path_parts</code></a></h4>

```python
domain_path_parts(name_parts: Sequence[str], default_domain: str) -> Tuple[str, List[str]]
```

<h4 id="flatten_list"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L132"><code>flatten_list</code></a></h4>

```python
flatten_list(container: Sequence[T]) -> Sequence[T]
```

<h4 id="dict_get"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L144"><code>dict_get</code></a></h4>

```python
dict_get(data_in: Dict[K, V], key: K, default: DefaultValue = None, map_function: Callable[[V], MapValue] | None = None) -> V | DefaultValue | MapValue
```

<h4 id="is_sequence"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L157"><code>is_sequence</code></a></h4>

```python
is_sequence(data_in: Any) -> bool
```

<h4 id="unordered_pair"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L161"><code>unordered_pair</code></a></h4>

```python
unordered_pair(data_in: Sequence[Any], first_type: type, second_type: type) -> Tuple[Any, Any]
```

<h4 id="maybe_unordered_pair"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L166"><code>maybe_unordered_pair</code></a></h4>

```python
maybe_unordered_pair(data_in: Any, first_type: type, second_type: type) -> Tuple[Any, Any] | None
```

<h4 id="recipe_condition"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L178"><code>recipe_condition</code></a></h4>

```python
recipe_condition(data_in: Json, strict: bool = False) -> List[JsonObject] | None
```

<h4 id="ingredient"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L191"><code>ingredient</code></a></h4>

```python
ingredient(data_in: Json) -> Json
```

<h4 id="item_predicate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L199"><code>item_predicate</code></a></h4>

```python
item_predicate(data_in: Json) -> Json
```

<h4 id="item_stack"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L214"><code>item_stack</code></a></h4>

```python
item_stack(data_in: Json) -> JsonObject
```

<h4 id="ingredient_list"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L230"><code>ingredient_list</code></a></h4>

```python
ingredient_list(data_in: Json) -> List[JsonObject]
```

<h4 id="item_stack_list"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L239"><code>item_stack_list</code></a></h4>

```python
item_stack_list(data_in: Json) -> List[JsonObject]
```

<h4 id="item_stack_dict"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L248"><code>item_stack_dict</code></a></h4>

```python
item_stack_dict(data_in: Json, default_char: str = '#') -> Dict[str, JsonObject]
```

<h4 id="parse_item_stack"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L257"><code>parse_item_stack</code></a></h4>

Allows the following formats to define either an item or a tag:
'namespace:path' -> item
'#namespace:path' -> tag
Also allows the following count specifiers
'1 item'
'3-5 item' (only if allow_ranges = True)
Returns (item name, is tag, minimum count, maximum count)

```python
parse_item_stack(data_in: str, allow_ranges: bool = True) -> Tuple[str, bool, int | None, int | None]
```

<h4 id="item_model_textures"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L292"><code>item_model_textures</code></a></h4>

```python
item_model_textures(data_in: Json) -> JsonObject
```

<h4 id="blockstate_multipart_parts"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L300"><code>blockstate_multipart_parts</code></a></h4>

```python
blockstate_multipart_parts(data_in: Sequence[Json]) -> List[JsonObject]
```

<h4 id="tag_entry"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L312"><code>tag_entry</code></a></h4>

```python
tag_entry(data_in: ResourceLocation | Sequence[str] | str | JsonObject, domain: str) -> str | JsonObject
```

<h4 id="lang_parts"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L325"><code>lang_parts</code></a></h4>

```python
lang_parts(data_in: Sequence[Json], entries: Dict[str, str] = None) -> Dict[str, str]
```

<h4 id="loot_pool"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L348"><code>loot_pool</code></a></h4>

```python
loot_pool(data_in: Json, loot_type: str) -> JsonObject
```

<h4 id="loot_entries"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L393"><code>loot_entries</code></a></h4>

```python
loot_entries(data_in: Json) -> List[JsonObject] | None
```

<h4 id="loot_functions"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L445"><code>loot_functions</code></a></h4>

```python
loot_functions(data_in: Json) -> List[JsonObject] | None
```

<h4 id="loot_conditions"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L463"><code>loot_conditions</code></a></h4>

```python
loot_conditions(data_in: Json) -> List[JsonObject] | None
```

<h4 id="loot_default_conditions"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L481"><code>loot_default_conditions</code></a></h4>

```python
loot_default_conditions(loot_type: str) -> List[JsonObject] | None
```

<h4 id="expand_configured"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L491"><code>expand_configured</code></a></h4>

Creates a configured object from multiple possibilities. Accepts:
- A tuple consisting of exactly two elements, the type name and the config
- Otherwise, data is assumed to be a ResourceIdentifier indicating a type name

```python
expand_configured(data: Json) -> JsonObject
```

<h4 id="configured_placement"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L504"><code>configured_placement</code></a></h4>

Creates a configured placement from multiple possibilities. Accepts:
- A tuple consisting of exactly two elements, the type name and optional additional parameters

- A string type name

```python
configured_placement(data: Json) -> JsonObject
```

<h4 id="configure"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L522"><code>configure</code></a></h4>

Creates a configured object with a type and config

```python
configure(type_name: ResourceIdentifier, config: JsonObject | None = None) -> JsonObject
```

<h4 id="vertical_anchor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L535"><code>vertical_anchor</code></a></h4>

```python
vertical_anchor(y: int, anchor: Any = 'absolute') -> Tuple[Any, int] | Dict[str, int] | int
```

<h4 id="as_vertical_anchor"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L539"><code>as_vertical_anchor</code></a></h4>

```python
as_vertical_anchor(va: Tuple[Any, int] | Dict[str, int] | int) -> Tuple[Any, int] | Dict[str, int] | int
```

<h4 id="block_state"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L553"><code>block_state</code></a></h4>

Converts a block state registry name, with optional properties to the format used by all block state codecs

```python
block_state(data: Json) -> JsonObject
```

<h4 id="validate_crafting_pattern"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/utils.py#L576"><code>validate_crafting_pattern</code></a></h4>

```python
validate_crafting_pattern(pattern: Sequence[str], max_width: int = 3, max_height: int = 3)
```
