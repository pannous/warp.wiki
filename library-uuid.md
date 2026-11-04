# UUIDs

Random version 4 UUIDs, checking and parsing them.

```warp
use uuid
```

## Examples

```warp
is_uuid(uuid())
```
→ `yes`

```warp
count(uuid())
```
→ `36`

```warp
is_uuid("not-a-uuid")
```
→ `no`

```warp
uuid_parsed("123e4567-e89b-12d3-a456-426614174000")
```
→ `[18, 62, 69, 103, 232, 155, 18, 211, 164, 86, 66, 102, 20, 23, 64, 0]`

Source: [lib/uuid.warp](https://github.com/pannous/warp/blob/main/lib/uuid.warp). Back to the [[library reference|library-reference]].
