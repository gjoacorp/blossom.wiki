*blossom* uses an **entity component system** (ECS) framework for improved performance and extensibility. This is provided by the [EnTT](https://github.com/skypjack/entt) library.

## ECS fundamentals

From a high-level perspective, an ECS is unsurprisingly comprised of: **Entities**, **components**, and **systems**. An entity is simply a unique ID, a component is a struct of data, and a system is a collection of logic that processes all entities that have a certain set of components.

For example, let's suppose that we have three components: `A`, `B`, and `C`. To reiterate, these are just structs containing some data. We might choose to create a system that is only interested in entities that have components `B` and `C` (i.e. both of them). This system will efficiently determine which entities have components `B` and `C` (using EnTT), read the data from the components, execute some logic, and then potentially write back data to some of the components.

To continue with this example, let's suppose `B` and `C` take the following form:
```cpp
struct B
{
  float x = 0.0F;
  float y = 0.0F;
}

struct C
{
  float z = 0.0F;
}
```
Moreover, let's suppose that our system, which we'll call `BC_system`, simply reads the two floats from `B`, adds them together, then stores the result in `C`. The code for this would like the following:

```cpp
class BC_system
{
  public:
    static void update(entt::registry& registry)
    {
      // Determine which entities have both components B and C
      auto view = registry.view<B, C>();
      // Iterate over the 3-tuples
      for ( auto [entity, B_comp, C_comp] : view.each() )
      {
        // Perform the system logic
        C_comp.z = B_comp.x + B_comp.y;
      }
    }
}
```
**Note:** The `entt::registry` is the data structure that keeps track of which entities have which components. It appears quite prolifically in the code base. 

Adding new behaviour to *blossom* is as simple as creating components to store some data of interest, then creating some systems to process this new data.

**Note:** All components in *blossom* are in the `blossom::component` namespace (located in `headers/components`), and all systems are in the `blossom::system` namespace (located in `headers/systems`). Feel free to take a look at them.

## What are the advantages of ECS?

The major advantages of using an ECS is that 

