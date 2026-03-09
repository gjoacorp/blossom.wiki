## Introduction

This article aims to provide the reader with a bird's eye view of *blossom*'s architecture. After reading, hopefully you'll leave with a better understanding of the major pieces in play in the engine. This should help empower you to make your own additions or spot improvements to be made in the existing code base.

## ECS fundamentals
*blossom* uses an **entity component system** (ECS) framework for improved performance and extensibility over the more traditional OOP approach. This is provided by the [EnTT](https://github.com/skypjack/entt) library.

From a high-level perspective, an ECS is unsurprisingly comprised of: **Entities**, **components**, and **systems**. An entity is simply a unique ID, a component is a struct of data, and a system is a collection of logic that processes all entities that have a certain set of components.

To provide an analogy, an entity is like a box that we can place components into. For the sake of the analogy, let's imagine that these components are things like screws, cogs, wheels, motors, and whatnot. The systems are like machines: They look in the box, check if it contains the correct components, and then do some sort of operation. For instance, a system might lengthen all screws by 1cm before returning them to the box, provided that the box being investigated actually contains a screw. If not, it's ignored by the system (in fact, the system never actually sees this box).

To consider a programmatic example, let's suppose that we have three components: `A`, `B`, and `C`. To reiterate, these are just structs containing some data. We might choose to create a system that is only interested in entities that have components `B` and `C` (i.e. both of them). This system will efficiently determine which entities have components `B` and `C` (using EnTT), read the data from the components, execute some logic, and then potentially write back data to some of the components.

To continue with this example, let's suppose that `B` and `C` take the following form:
```cpp
struct B
{
  float x = 0.0F;
  float y = 0.0F;
};

struct C
{
  float z = 0.0F;
};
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

## How to optimise components

The golden rule to adhere to when creating components is: Make them as small as physically possible. As we'll see, achieving this has some nuance. 

### Alignment requirements

Every type/object in C++ has an [alignment requirement](https://en.cppreference.com/w/cpp/language/objects.html#Alignment). This can be queried by `alignof(type)`. For example, `alignof(float)` returns 4 (bytes) and `alignof(char)` returns 1.

### Padding

Now that we know about alignment requirements, we'll ask the following question: How large is the struct `D`?

```cpp
struct D
{
  float a;
  char  b;
  float c;
  char  d;
  float e;
};
```
Well, `D` contains three floats and two chars, so it's theoretical total size is `(3 * 4) + (2 * 1) = 14` bytes. This calculation assumes that it's stored in memory in the following form:

```
aaaabccccdeeee
```
However, `sizeof(D)` returns 20 bytes, which is 6 bytes larger than the theoretical size. What's going on here?

The reason for this difference is that floats have a 4 byte alignment requirement, so `D` is actually stored in memory as:

```
aaaab***ccccd***eeee
```
The asterisks show where **padding** is placed such that the alignment requirements can be met.

If, however, we reorganise `D` as shown below,

```cpp
struct D
{
  float a;
  float c;
  float e;
  char  b;
  char  d;
};
```
then it now gets stored in memory as:
```
aaaacccceeeebd*
```
Hence, it's now 16 bytes, with a single byte of padding.

Thus, when designing components, it's important to consider the alignment requirements of the types that are stored within to achieve maximum cache-efficiency.

## Optimising systems

Referring to the `BC_system` introduced earlier, its `update` function makes one expensive assumption: Every entity's `B` component has changed since the previous call to `update`. What is meant by this is that `update` performs `C_comp.z = B_comp.x + B_comp.y` irrespective of whether `B_comp` has actually changed since the last call. 

This is not the system's fault: It has no knowledge of what the previous state of `B_comp` was. However, if this system processed 1,000,000 entities with unchanging `B` components, it would be performing 1,000,000 operations every single update call when it actually only needs to perform these 1,000,000 operations once. All future `update` calls should effectively do nothing.