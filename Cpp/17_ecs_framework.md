# ⚡ Project 17: Entity Component System

## Overview
Build an ECS framework for game development.

## Learning Objectives
- Data-oriented design
- Component composition
- Type erasure patterns
- Cache-friendly memory layouts

## Implementation

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
#include <memory>
#include <typeindex>
#include <bitset>
#include <functional>
#include <algorithm>

// Entity is just an ID
using Entity = uint32_t;
constexpr size_t MAX_COMPONENTS = 32;
using ComponentMask = std::bitset<MAX_COMPONENTS>;

// Component type ID generator
class ComponentTypeID {
    static inline size_t counter = 0;
public:
    template<typename T>
    static size_t get() {
        static size_t id = counter++;
        return id;
    }
};

// Base component pool
class IComponentPool {
public:
    virtual ~IComponentPool() = default;
    virtual void entityDestroyed(Entity entity) = 0;
};

// Typed component pool - stores components contiguously
template<typename T>
class ComponentPool : public IComponentPool {
    std::vector<T> components;
    std::unordered_map<Entity, size_t> entityToIndex;
    std::unordered_map<size_t, Entity> indexToEntity;
    
public:
    void insert(Entity entity, T component) {
        size_t index = components.size();
        components.push_back(std::move(component));
        entityToIndex[entity] = index;
        indexToEntity[index] = entity;
    }
    
    void remove(Entity entity) {
        auto it = entityToIndex.find(entity);
        if (it == entityToIndex.end()) return;
        
        size_t removedIndex = it->second;
        size_t lastIndex = components.size() - 1;
        
        // Move last element to removed position
        if (removedIndex != lastIndex) {
            components[removedIndex] = std::move(components[lastIndex]);
            
            Entity lastEntity = indexToEntity[lastIndex];
            entityToIndex[lastEntity] = removedIndex;
            indexToEntity[removedIndex] = lastEntity;
        }
        
        components.pop_back();
        entityToIndex.erase(entity);
        indexToEntity.erase(lastIndex);
    }
    
    T* get(Entity entity) {
        auto it = entityToIndex.find(entity);
        if (it == entityToIndex.end()) return nullptr;
        return &components[it->second];
    }
    
    void entityDestroyed(Entity entity) override {
        remove(entity);
    }
    
    auto begin() { return components.begin(); }
    auto end() { return components.end(); }
};

// World - manages entities and components
class World {
    Entity nextEntity = 0;
    std::vector<Entity> availableEntities;
    std::unordered_map<Entity, ComponentMask> entityMasks;
    std::unordered_map<std::type_index, std::unique_ptr<IComponentPool>> pools;
    
public:
    Entity createEntity() {
        Entity entity;
        if (!availableEntities.empty()) {
            entity = availableEntities.back();
            availableEntities.pop_back();
        } else {
            entity = nextEntity++;
        }
        entityMasks[entity] = ComponentMask();
        return entity;
    }
    
    void destroyEntity(Entity entity) {
        for (auto& [type, pool] : pools) {
            pool->entityDestroyed(entity);
        }
        entityMasks.erase(entity);
        availableEntities.push_back(entity);
    }
    
    template<typename T, typename... Args>
    T& addComponent(Entity entity, Args&&... args) {
        T component(std::forward<Args>(args)...);
        
        auto& pool = getPool<T>();
        pool.insert(entity, std::move(component));
        
        entityMasks[entity].set(ComponentTypeID::get<T>());
        
        return *pool.get(entity);
    }
    
    template<typename T>
    void removeComponent(Entity entity) {
        getPool<T>().remove(entity);
        entityMasks[entity].reset(ComponentTypeID::get<T>());
    }
    
    template<typename T>
    T* getComponent(Entity entity) {
        return getPool<T>().get(entity);
    }
    
    template<typename T>
    bool hasComponent(Entity entity) {
        return entityMasks[entity].test(ComponentTypeID::get<T>());
    }
    
    // Query entities with specific components
    template<typename... Components>
    std::vector<Entity> query() {
        ComponentMask required;
        (required.set(ComponentTypeID::get<Components>()), ...);
        
        std::vector<Entity> result;
        for (const auto& [entity, mask] : entityMasks) {
            if ((mask & required) == required) {
                result.push_back(entity);
            }
        }
        return result;
    }
    
    // Iterate over entities with components
    template<typename... Components, typename Func>
    void each(Func&& func) {
        for (Entity entity : query<Components...>()) {
            func(entity, *getComponent<Components>(entity)...);
        }
    }

private:
    template<typename T>
    ComponentPool<T>& getPool() {
        std::type_index type = typeid(T);
        if (pools.find(type) == pools.end()) {
            pools[type] = std::make_unique<ComponentPool<T>>();
        }
        return static_cast<ComponentPool<T>&>(*pools[type]);
    }
};

// Example components
struct Position {
    float x, y;
};

struct Velocity {
    float dx, dy;
};

struct Health {
    int current, max;
};

struct Name {
    std::string value;
};

// Example systems (functions that operate on components)
void movementSystem(World& world, float dt) {
    world.each<Position, Velocity>([dt](Entity, Position& pos, Velocity& vel) {
        pos.x += vel.dx * dt;
        pos.y += vel.dy * dt;
    });
}

void damageSystem(World& world, Entity target, int damage) {
    if (auto* health = world.getComponent<Health>(target)) {
        health->current -= damage;
        if (health->current < 0) health->current = 0;
    }
}

void printEntities(World& world) {
    std::cout << "\nEntity States:\n";
    world.each<Name, Position>([&](Entity e, Name& name, Position& pos) {
        std::cout << name.value << " at (" << pos.x << ", " << pos.y << ")";
        
        if (auto* health = world.getComponent<Health>(e)) {
            std::cout << " HP: " << health->current << "/" << health->max;
        }
        std::cout << "\n";
    });
}

int main() {
    World world;
    
    // Create player
    Entity player = world.createEntity();
    world.addComponent<Name>(player, "Hero");
    world.addComponent<Position>(player, 0.0f, 0.0f);
    world.addComponent<Velocity>(player, 1.0f, 0.5f);
    world.addComponent<Health>(player, 100, 100);
    
    // Create enemy
    Entity enemy = world.createEntity();
    world.addComponent<Name>(enemy, "Goblin");
    world.addComponent<Position>(enemy, 10.0f, 5.0f);
    world.addComponent<Velocity>(enemy, -0.5f, 0.0f);
    world.addComponent<Health>(enemy, 30, 30);
    
    // Create static object (no velocity)
    Entity rock = world.createEntity();
    world.addComponent<Name>(rock, "Rock");
    world.addComponent<Position>(rock, 5.0f, 5.0f);
    
    std::cout << "Initial state:";
    printEntities(world);
    
    // Simulate game loop
    std::cout << "\nSimulating 3 time steps...\n";
    for (int i = 0; i < 3; i++) {
        movementSystem(world, 1.0f);
    }
    
    printEntities(world);
    
    // Combat
    std::cout << "\nGoblin attacks Hero for 25 damage!\n";
    damageSystem(world, player, 25);
    
    std::cout << "Hero attacks Goblin for 15 damage!\n";
    damageSystem(world, enemy, 15);
    
    printEntities(world);
    
    // Query specific entities
    std::cout << "\nEntities with Velocity:\n";
    for (Entity e : world.query<Velocity>()) {
        auto* name = world.getComponent<Name>(e);
        auto* vel = world.getComponent<Velocity>(e);
        std::cout << "  " << name->value << ": vel(" << vel->dx << ", " << vel->dy << ")\n";
    }
    
    return 0;
}
```

## Key Concepts
- **Entity**: Just an ID, no data
- **Component**: Pure data, no behavior
- **System**: Logic operating on components
- **Archetype**: Set of component types
- **Data locality**: Components stored contiguously
