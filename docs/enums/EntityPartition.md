---
tags:
  - Enum
---
# Enum "EntityPartition"

???+ tip "Bitset Calculator"
    [](#){: .bitsetCalculator }

|DLC|Value|Enumerator|Comment|
|:--|:--|:--|:--|
|[ ](#){: .alldlc .tooltip .badge }|1 << 0 |FAMILIAR {: .copyable } | Doesn't include Cube Baby |
|[ ](#){: .alldlc .tooltip .badge }|1 << 1 |BULLET {: .copyable } |  |
|[ ](#){: .alldlc .tooltip .badge }|1 << 2 |TEAR {: .copyable } | Includes knives |
|[ ](#){: .alldlc .tooltip .badge }|1 << 3 |ENEMY {: .copyable } | Includes bombs and Cube Baby |
|[ ](#){: .alldlc .tooltip .badge }|1 << 4 |PICKUP {: .copyable } | Includes beggars/machines |
|[ ](#){: .alldlc .tooltip .badge }|1 << 5 |PLAYER {: .copyable } |  |
|[ ](#){: .alldlc .tooltip .badge }|1 << 6 |EFFECT {: .copyable } | Effects are only returned by [Isaac.FindInRadius](../Isaac.md#findinradius) if its [EntityCollisionClass](./EntityCollisionClass.md) is NOT set to `ENTCOLL_NONE`! |
