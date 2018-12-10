# ECS

The MemECS is a simple abstraction of the [composite reuse principle](https://en.wikipedia.org/wiki/Composition_over_inheritance). 

# Docs
## Core
### Entity
```cpp
namespace ecs {
	struct Entity {
		int id;
                EntityType type;
		Entity(int id, EntityType type);
		bool has<T>();
		Component& get<T>();
	};
}
```
Entities have a `has` and a `get` method to check for and retrieve [components](#Component). The type variable is used for sorting.

### Component
```cpp
namespace ecs {
	struct Component {
		Component(Entity e);
		Entity& entity();
	};
}
```
Component is an abstract base struct, to be derived by the using library/codebase. A derived class should _only_ add member variables (and possibly, but rarely, operator overloads).

### System
```cpp
namespace ecs {
	class System {	
		virtual void run(EntityManager &em);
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
                class EntityBuilder;

		EntityBuilder create_entity();
		T& create_component<T>(Entity& entity, ...varargs);
		vector<Entity&> get_entities();
                vector<Entity&> get_entities_by_type();
		vector<Entity&> get_entities_with_component<T>():
		vector<T&> get_components_of_type<T>();
		Query<T> query_all_entities();
		Query<T> query_entities(EntityType type);
		Query<T> query_components<T>();
	};
}
```
The EntityManager is the single owner of all [entities](#Entity), [components](#Component), and [systems](#System). It exposes various methods for both the creation, retrieval, and running of it's members.
#### create_entity
Create a new [entity](#Entity) with a unique ID (incrementing integers).
#### create_component
Create a new [component](#Component) of type `T`, where type `T` should be derived from [component](#Component). This function accepts a variable list of arguments, which should be the same as the constructor arguments of `T`.
#### create_system
Create a new [system](#System) of type `T`, where type `T` should be derived from [system](#System). This function accepts a variable list of arguments, which should be the same as the constructor arguments of `T`. If `T` has any arguments, the [scope](#System-Scopes) should be explicitly stated (as the first argument). Otherwise, the [scope](#System-Scopes) defaults to `update`.
#### get_entities
Retrieve all [entities](#Entity).
#### get_entities_with_component
Retrieve all [entities](#Entity) with a component of type `T`. Uses `entity.has<T>` internally.
#### get_components_of_type
Retrieve all [components](#Component) of type `T`.
#### query_*
Expose a [query](#Query) object on the collection of type `T`.
#### update
Call `run` on all [systems](#System) within the scope. The default scope is `update`. 

## Entity Building
### EntityBuilder
```cpp
namespace ecs {
	namespace builder {
		struct EntityBuilder {
			EntityBuilder(EntityManager &em);
			const EntityBuilder& create_entity();
			const EntityBuilder& with_component<T>(...varargs);
			Entity& get();
		};
	}
};
```
An EntityBuilder is a abstraction of composing the components of the entity. `create_entity` creates a new cached entity. While this means that a single EntityBuilder can be reused for multiple entities, this is not recommended. `with_component` calls [`add_component`](#add-component) with the cached [entity](#entity) as it's first parameter.

## Queries
### Query
```cpp
namespace ecs::query {
		class ComponentQuery<T> {
			ComponentQuery(vector<T&> collection);
			ComponentQuery<T> where(Predicate<T> predicate);
			T* first(Predicate<T> predicate);
			T* first();
			std::vector<std::reference_wrapper<T>> to_vector();
		};
};
```

ComponentQuery is an abstraction of the `std::algorithm` library. The object wraps a collection of [Component](#component) references, and allows for [LINQ](https://nl.wikipedia.org/wiki/Language_Integrated_Query)-style querying, using (lambda) [predicates](#predicate).

#### where
Create a new ComponentQuery<T> with only the elements matching the predicate.
#### first
Return the first element of the current ComponentQuery<T>. Alternatively, return the first element of the current ComponentQuery<T> matching the [predicate](#predicate).
#### to_vector
Create a vector of the currently queried components.

#### Predicate

Predicate is a typealias for `std::function<bool(T&)>`.

## Eventing

### Event
```cpp
namespace ecs::eventing {
		class Event<TEventArgs> {
			virtual void bind(Subscriber s);
			virtual void operator += (Subscriber s);
			virtual void fire(EntityManager& em, TEventArgs ea);
		};
};
```
An event is an action that does need to happen every [System](#system) run cycle. Instead, depending on the state of components, subscribers get fired.

#### bind
Bind subscribes a function to the event. The `+=` operate is an alias for bind.
#### fire
Fire sends the TEventArgs to every subscriber.
#### Subscriber
Subscriber is a typealias for `std::function<void(EntityManager&, TEventArgs)>`.
#### System Binding
Because certain actions require dependencies, some subscribed functions are member functions of [systems](#system). To subscribe these, call the function `bind(event, system, function_pointer);`.

### EventArgs
```cpp
namespace ecs::eventing {
		struct EventArgs {};
};
```

An empty struct, for [events](#event) that do not wish to pass any parameters.