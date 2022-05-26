A collection of helper functions for creating common vanilla block state Jsons.

Usage:
```python
from mcresources import block_states
```

## Methods

<h4 id="slab_variants"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L17"><code>slab_variants</code></a></h4>

```python
slab_variants(block: str, block_slab: str, block_slab_top: str) -> JsonObject
```

<h4 id="stairs_variants"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L25"><code>stairs_variants</code></a></h4>

```python
stairs_variants(stairs: str, stairs_inner: str, stairs_outer: str) -> JsonObject
```

<h4 id="fence_multipart"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L70"><code>fence_multipart</code></a></h4>

```python
fence_multipart(fence_post: str, fence_side: str) -> Json
```

<h4 id="fence_gate_variants"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L80"><code>fence_gate_variants</code></a></h4>

```python
fence_gate_variants(fence_gate: str, fence_gate_open: str, fence_gate_wall: str, fence_gate_wall_open: str) -> JsonObject
```

<h4 id="wall_multipart"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L101"><code>wall_multipart</code></a></h4>

```python
wall_multipart(wall_post: str, wall_side: str, wall_side_tall: str) -> Json
```

<h4 id="door_blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L115"><code>door_blockstate</code></a></h4>

```python
door_blockstate(door_bottom: str, door_bottom_hinge: str, door_top: str, door_top_hinge: str) -> JsonObject
```

<h4 id="trapdoor_blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L152"><code>trapdoor_blockstate</code></a></h4>

```python
trapdoor_blockstate(trapdoor_bottom: str, trapdoor_top: str, trapdoor_open: str) -> JsonObject
```

<h4 id="button_blockstate"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L173"><code>button_blockstate</code></a></h4>

```python
button_blockstate(button: str, pressed: str) -> JsonObject
```

<h4 id="pressure_plate_variants"><a href="https://github.com/alcatrazEscapee/mcresources/blob/main/mcresources/block_states.py#L202"><code>pressure_plate_variants</code></a></h4>

```python
pressure_plate_variants(pressure_plate: str, pressure_plate_down: str) -> JsonObject
```
