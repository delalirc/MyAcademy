# ⚡ Project 24: Mini Game Engine

## Overview
Build a simple 2D game engine with core systems.

## Learning Objectives
- Game loop architecture
- Event handling
- Scene management
- Component-based design

## Implementation

```cpp
#include <iostream>
#include <vector>
#include <memory>
#include <unordered_map>
#include <functional>
#include <chrono>
#include <thread>
#include <queue>
#include <cmath>

// Forward declarations
class GameObject;
class Scene;
class Engine;

// Vector2D
struct Vec2 {
    float x = 0, y = 0;
    
    Vec2 operator+(const Vec2& v) const { return {x + v.x, y + v.y}; }
    Vec2 operator-(const Vec2& v) const { return {x - v.x, y - v.y}; }
    Vec2 operator*(float s) const { return {x * s, y * s}; }
    float magnitude() const { return std::sqrt(x*x + y*y); }
    Vec2 normalized() const { 
        float m = magnitude();
        return m > 0 ? Vec2{x/m, y/m} : Vec2{0, 0};
    }
};

// Event System
enum class EventType {
    KeyPressed, KeyReleased,
    MouseMoved, MouseClicked,
    CollisionEnter, CollisionExit,
    Custom
};

struct Event {
    EventType type;
    int keyCode = 0;
    Vec2 position;
    GameObject* target = nullptr;
    std::string customType;
};

class EventDispatcher {
    std::unordered_map<EventType, std::vector<std::function<void(const Event&)>>> listeners;
    std::queue<Event> eventQueue;
    
public:
    void subscribe(EventType type, std::function<void(const Event&)> handler) {
        listeners[type].push_back(handler);
    }
    
    void emit(const Event& event) {
        eventQueue.push(event);
    }
    
    void dispatch() {
        while (!eventQueue.empty()) {
            Event event = eventQueue.front();
            eventQueue.pop();
            
            auto it = listeners.find(event.type);
            if (it != listeners.end()) {
                for (auto& handler : it->second) {
                    handler(event);
                }
            }
        }
    }
};

// Component base class
class Component {
public:
    GameObject* owner = nullptr;
    bool enabled = true;
    
    virtual ~Component() = default;
    virtual void start() {}
    virtual void update(float dt) {}
    virtual void render() {}
};

// Transform Component
class Transform : public Component {
public:
    Vec2 position;
    float rotation = 0;
    Vec2 scale = {1, 1};
    
    void translate(Vec2 delta) {
        position = position + delta;
    }
    
    void rotate(float degrees) {
        rotation += degrees;
    }
};

// Rigidbody Component
class Rigidbody : public Component {
public:
    Vec2 velocity;
    Vec2 acceleration;
    float mass = 1.0f;
    float drag = 0.1f;
    bool useGravity = false;
    
    void addForce(Vec2 force) {
        acceleration = acceleration + force * (1.0f / mass);
    }
    
    void update(float dt) override;
};

// Collider Component
class BoxCollider : public Component {
public:
    Vec2 size = {1, 1};
    Vec2 offset;
    bool isTrigger = false;
    
    bool overlaps(const BoxCollider& other) const;
};

// Sprite Component (simplified)
class Sprite : public Component {
public:
    char symbol = '*';
    int layer = 0;
    
    void render() override {
        // In a real engine, this would draw to screen
    }
};

// Script Component
class Script : public Component {
public:
    virtual void onCollisionEnter(GameObject* other) {}
    virtual void onCollisionExit(GameObject* other) {}
};

// GameObject
class GameObject {
    std::vector<std::unique_ptr<Component>> components;
    
public:
    std::string name;
    std::string tag;
    bool active = true;
    Transform* transform = nullptr;
    
    GameObject(const std::string& n = "GameObject") : name(n) {
        transform = addComponent<Transform>();
    }
    
    template<typename T, typename... Args>
    T* addComponent(Args&&... args) {
        auto component = std::make_unique<T>(std::forward<Args>(args)...);
        T* ptr = component.get();
        ptr->owner = this;
        components.push_back(std::move(component));
        return ptr;
    }
    
    template<typename T>
    T* getComponent() {
        for (auto& comp : components) {
            if (T* t = dynamic_cast<T*>(comp.get())) {
                return t;
            }
        }
        return nullptr;
    }
    
    void start() {
        for (auto& comp : components) {
            comp->start();
        }
    }
    
    void update(float dt) {
        if (!active) return;
        for (auto& comp : components) {
            if (comp->enabled) {
                comp->update(dt);
            }
        }
    }
    
    void render() {
        if (!active) return;
        for (auto& comp : components) {
            if (comp->enabled) {
                comp->render();
            }
        }
    }
};

// Rigidbody update implementation
void Rigidbody::update(float dt) {
    if (useGravity) {
        acceleration.y += 9.8f;
    }
    
    velocity = velocity + acceleration * dt;
    velocity = velocity * (1.0f - drag * dt);
    
    if (owner->transform) {
        owner->transform->translate(velocity * dt);
    }
    
    acceleration = {0, 0};
}

// BoxCollider overlap check
bool BoxCollider::overlaps(const BoxCollider& other) const {
    if (!owner || !other.owner) return false;
    
    Vec2 posA = owner->transform->position + offset;
    Vec2 posB = other.owner->transform->position + other.offset;
    
    return std::abs(posA.x - posB.x) < (size.x + other.size.x) / 2 &&
           std::abs(posA.y - posB.y) < (size.y + other.size.y) / 2;
}

// Scene
class Scene {
    std::vector<std::unique_ptr<GameObject>> objects;
    
public:
    std::string name;
    
    Scene(const std::string& n = "Scene") : name(n) {}
    
    GameObject* createObject(const std::string& name = "GameObject") {
        auto obj = std::make_unique<GameObject>(name);
        GameObject* ptr = obj.get();
        objects.push_back(std::move(obj));
        return ptr;
    }
    
    void start() {
        for (auto& obj : objects) {
            obj->start();
        }
    }
    
    void update(float dt) {
        for (auto& obj : objects) {
            obj->update(dt);
        }
        checkCollisions();
    }
    
    void render() {
        for (auto& obj : objects) {
            obj->render();
        }
    }
    
    std::vector<GameObject*> findByTag(const std::string& tag) {
        std::vector<GameObject*> result;
        for (auto& obj : objects) {
            if (obj->tag == tag) {
                result.push_back(obj.get());
            }
        }
        return result;
    }

private:
    void checkCollisions() {
        for (size_t i = 0; i < objects.size(); i++) {
            auto* colA = objects[i]->getComponent<BoxCollider>();
            if (!colA) continue;
            
            for (size_t j = i + 1; j < objects.size(); j++) {
                auto* colB = objects[j]->getComponent<BoxCollider>();
                if (!colB) continue;
                
                if (colA->overlaps(*colB)) {
                    if (auto* scriptA = objects[i]->getComponent<Script>()) {
                        scriptA->onCollisionEnter(objects[j].get());
                    }
                    if (auto* scriptB = objects[j]->getComponent<Script>()) {
                        scriptB->onCollisionEnter(objects[i].get());
                    }
                }
            }
        }
    }
};

// Engine
class Engine {
    std::unique_ptr<Scene> currentScene;
    EventDispatcher events;
    bool running = false;
    float fixedDeltaTime = 1.0f / 60.0f;
    
public:
    void loadScene(std::unique_ptr<Scene> scene) {
        currentScene = std::move(scene);
        if (currentScene) {
            currentScene->start();
        }
    }
    
    void run(int frames = 100) {
        running = true;
        
        auto lastTime = std::chrono::high_resolution_clock::now();
        int frameCount = 0;
        
        while (running && frameCount < frames) {
            auto now = std::chrono::high_resolution_clock::now();
            float dt = std::chrono::duration<float>(now - lastTime).count();
            lastTime = now;
            
            // Process events
            events.dispatch();
            
            // Update
            if (currentScene) {
                currentScene->update(fixedDeltaTime);
            }
            
            // Render (simplified - just print state)
            if (frameCount % 20 == 0) {
                render();
            }
            
            frameCount++;
            std::this_thread::sleep_for(std::chrono::milliseconds(16));
        }
    }
    
    void stop() { running = false; }
    EventDispatcher& getEvents() { return events; }

private:
    void render() {
        std::cout << "\n--- Frame ---\n";
        if (currentScene) {
            currentScene->render();
        }
    }
};

// Example game script
class PlayerController : public Script {
public:
    float speed = 5.0f;
    
    void update(float dt) override {
        // Simulated input
        owner->transform->translate({speed * dt, 0});
    }
    
    void onCollisionEnter(GameObject* other) override {
        std::cout << owner->name << " collided with " << other->name << "\n";
    }
};

int main() {
    std::cout << "Mini Game Engine Demo\n\n";
    
    Engine engine;
    
    // Create scene
    auto scene = std::make_unique<Scene>("Level1");
    
    // Create player
    auto* player = scene->createObject("Player");
    player->tag = "Player";
    player->transform->position = {0, 0};
    player->addComponent<Sprite>()->symbol = '@';
    player->addComponent<Rigidbody>();
    player->addComponent<BoxCollider>()->size = {1, 1};
    player->addComponent<PlayerController>()->speed = 2.0f;
    
    // Create enemy
    auto* enemy = scene->createObject("Enemy");
    enemy->tag = "Enemy";
    enemy->transform->position = {10, 0};
    enemy->addComponent<Sprite>()->symbol = 'E';
    enemy->addComponent<BoxCollider>()->size = {1, 1};
    
    // Create collectible
    auto* coin = scene->createObject("Coin");
    coin->tag = "Collectible";
    coin->transform->position = {5, 0};
    coin->addComponent<Sprite>()->symbol = 'O';
    auto* coinCol = coin->addComponent<BoxCollider>();
    coinCol->size = {0.5f, 0.5f};
    coinCol->isTrigger = true;
    
    std::cout << "Scene: " << scene->name << "\n";
    std::cout << "Objects: Player, Enemy, Coin\n";
    std::cout << "\nRunning simulation...\n";
    
    engine.loadScene(std::move(scene));
    engine.run(60);  // Run for 60 frames
    
    std::cout << "\nEngine stopped.\n";
    
    return 0;
}
```

## Key Concepts
- **Game loop**: Update, Render cycle
- **Components**: Modular behaviors
- **Events**: Decoupled communication
- **Scene graph**: Object hierarchy
- **Collision detection**: AABB overlap
