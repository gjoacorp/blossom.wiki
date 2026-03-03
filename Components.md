## `transform`

**Description:** Used to store an entity's position, rotation, and scale data each as a `glm::vec3`.

**Size:** 36 bytes.

## `transform_matrix`

**Description:** Used to store an entity's local-to-world matrix as a `glm::mat4`. 

**Size:** 64 bytes.

**Additional:** This matrix is initialised as the $4 \times 4$ identity matrix.