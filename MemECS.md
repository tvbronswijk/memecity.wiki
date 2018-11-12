The MemECS is a simple abstraction of the [composite reuse principle](https://en.wikipedia.org/wiki/Composition_over_inheritance). 

# ECS


# Docs
## Core
### Entity
```cpp
struct Entity {
	protected:
		collection<Component> _components;
	public:
		int id;
		Entity(int id);
		bool has<Component>();
		Component get<Component>();
	};
```
Entities have a `has` and a `get` method to check for and retrieve components.

### Component
```cpp
	struct Component {
		Entity entity;
		Component(Entity e);
	};
```
Component is an abstract base struct, to be derived by the using library/codebase. A derived class should _only_ add member variables (and possibly, but rarely, operator overloads).

### System
```cpp
class System {	
	public:
		const enum Scope { draw, update };
		System();
		virtual void run(EntityManager em);
	};
```
Systems are abstract base classes that deliver business logic to the ECS. Because MemECS is a game ECS, two scopes have been added; `draw` and `update`. `draw` scoped systems should be called based on the draw-loop of the game. `update` scoped systems can be called independently.

### EntityManager

## Entity Building
### EntityBuilder

## Queries
### Query<T>

## Eventing

### Event<T>

### EventArgs

