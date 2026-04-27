## `component::transform`

### Purpose

The transform component can be used to endow an entity with world-space positional, local-space rotational, and local-space scaling information.

### Source code

```cpp
#ifndef BLOSSOM_COMPONENT_TRANSFORM_H
#define BLOSSOM_COMPONENT_TRANSFORM_H

#include <glm/glm.hpp>

namespace blossom::component
{
  struct transform
  {
    glm::vec3 position = { 0.0F, 0.0F, 0.0F };
    glm::vec3 rotation = { 0.0F, 0.0F, 0.0F };
    glm::vec3 scale    = { 1.0F, 1.0F, 1.0F };
  };
}

#endif 
```
### Queried by

- `system::transform`
## `component::transform_matrix`

### Purpose

The transform matrix component can be used to endow an entity with a $4 \times 4$ model matrix[^1].

[^1]: This is the matrix that moves points from local-space to world-space.