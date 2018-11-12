The MemECS is a simple abstraction of the [composite reuse principle](https://en.wikipedia.org/wiki/Composition_over_inheritance). 

# ECS


# Docs
## Core
### Entity
```cpp
namespace ecs {
	struct Entity {
	protected:
		collection<Component> _components;
	public:
		int id;
		Entity(int id);
		bool has<Component>();
		Component get<Component>();
	};
}
```
Entities have a `has` and a `get` method to check for and retrieve [components](#Component).

### Component
```cpp
namespace ecs {
	struct Component {
		Entity entity;
		Component(Entity e);
	};
}
```
Component is an abstract base struct, to be derived by the using library/codebase. A derived class should _only_ add member variables (and possibly, but rarely, operator overloads).

### System
```cpp
namespace ecs {
	class System {	
	public:
		const enum Scope { draw, update };
		System();
		virtual void run(EntityManager em);
	};
}
```
Systems are abstract base classes that deliver business logic to the ECS. Because MemECS is a game ECS, two scopes have been added; `draw` and `update`. `draw` scoped systems should be called based on the draw-loop of the game. `update` scoped systems can be called independently.
#### System Scopes
```cpp
{
    draw,
    update
}
```

### EntityManager
```cpp
namespace ecs {	
	class EntityManager {
	public:
		Entity create_entity();
		T create_component<T>(Args&&... args);
		T create_system<T>(System::Scope scope = System::update, Args&&... args);
		collection<Entity> get_entities();
		collection<Entity> get_entities_with_component<T>():
		collection<T> get_components_of_type<T>();
		ComponentQuery<T> query<T>();
		void update(System::Scope scope = System::update);
	};
}
```
The EntityManager is the single owner of all [entities](#Entity), [components](#Component), and [systems](#System). It exposes various methods for both the creation, retrieval, and running of it's members.
#### create_entity
Create a new [entity](#Entity) with a unique ID (incrementing integers).
#### create_component
Create a new [component](#Component) of type `T`, where type `T` should be derived from [component](#Component). This function accepts a variable list of arguments, which should be the same as the constructor arguments of `T`.
#### create_component
Create a new [system](#System) of type `T`, where type `T` should be derived from [system](#System). This function accepts a variable list of arguments, which should be the same as the constructor arguments of `T`. If `T` has any arguments, the [scope](#System-Scopes) should be explicitly stated (as the first argument). Otherwise, the [scope](#System-Scopes) defaults to `update`.
#### get_entities
Retrieve all [entities](#Entity).
#### get_entities_with_component
Retrieve all [entities](#Entity) with a component of type `T`. Uses `entity.has<T>` internally.
#### get_components_of_type
Retrieve all [components](#Component) of type `T`.
#### query
Expose a [query](#ComponentQuery) object on the collection of type `T`.
#### update
Call `run` on all [systems](#System) within the scope. The default scope is `update`. 

## Entity Building
### EntityBuilder
```cpp
namespace ecs {
	namespace builder {
		struct EntityBuilder {
			Entity entity;
			EntityBuilder(EntityManager em) {};
			EntityBuilder create_entity();
			EntityBuilder with_component(Args&&... args);
			Entity get();
		};
	}
};
```

## Queries
### ComponentQuery

## Eventing

### Event

### EventArgs

