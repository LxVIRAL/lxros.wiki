# C++ API

This page documents the current C++ interface of LxROS.

For an overview of the project, see:
- [[LxROS Overview|Home]]

For the Python bindings, see:
- [[Python API]]

The C++ layer is a thin convenience wrapper over `rclcpp`.  
It provides:

- a global context and executor (`lxros::init`, `lxros::run`, `lxros::spin_some`, `lxros::spin_for`)  
- a lightweight node wrapper (`lxros::LxNode`)  
- ROS1-style publisher and subscription wrappers (`lxros::Publisher`, `lxros::Subscription`)  

Several features (timers, services, actions) are still to be implemented.

---

## 1. Quickstart

### 1.1 Minimal talker

```cpp
#include <lxros/lxros.hpp>
#include <lxros/lx_node.hpp>
#include <std_msgs/msg/string.hpp>

int main(int argc, char** argv)
{
    lxros::init(argc, argv);

    lxros::LxNode node("talker");
    auto pub = node.pub<std_msgs::msg::String>("chatter", 10);

    int i = 0;
    rclcpp::Rate rate(10.0);

    while (rclcpp::ok()) {
        std_msgs::msg::String msg;
        msg.data = "hello " + std::to_string(i++);
        pub.publish(msg);

        lxros::spin_some();  // process callbacks for all registered nodes
        rate.sleep();
    }

    return 0;
}
```

### 1.2 Minimal listener

```cpp
#include <lxros/lxros.hpp>
#include <lxros/lx_node.hpp>
#include <std_msgs/msg/string.hpp>
#include <iostream>

int main(int argc, char** argv)
{
    lxros::init(argc, argv);

    lxros::LxNode node("listener");

    node.sub<std_msgs::msg::String>(
        "chatter",
        [](const std_msgs::msg::String& msg) {
            std::cout << "heard: " << msg.data << std::endl;
        },
        10
    );

    lxros::run();  // block and spin the shared executor
    return 0;
}
```

---

## 2. Headers and Namespaces

The main headers are:

```cpp
#include <lxros/lxros.hpp>     // top-level init / spin helpers
#include <lxros/lx_node.hpp>   // LxNode, Publisher, Subscription
// (internal) #include <lxros/detail/lx_context.hpp>
```

All public C++ symbols live in the `lxros` namespace.  
Internal context utilities live in `lxros::detail`.

---

## 3. Top-Level Functions (`lxros.hpp`)

```cpp
namespace lxros {

void init(int& argc, char** argv);
void run();
void spin_some();
void spin_for(std::chrono::nanoseconds dt);

} // namespace lxros
```

### 3.1 `init`

```cpp
inline void init(int& argc, char** argv)
{
    detail::LxContext::instance().init(argc, argv);
}
```

- Ensures `rclcpp::init` is called (inside the context).
- Prepares the shared executor and internal structures.

Call this once, early in `main`.

### 3.2 `run`

```cpp
inline void run()
{
    detail::LxContext::instance().spin();
}
```

- Spins the shared executor until shutdown.
- Processes callbacks for all nodes registered with the context.

### 3.3 `spin_some`

```cpp
inline void spin_some()
{
    detail::LxContext::instance().spin_some();
}
```

- Non-blocking (or short-blocking) spin on the shared executor.
- Intended for integration with custom control loops.

Exact behaviour depends on the implementation of `LxContext::spin_some()` (see “Still to do”, as the context internals are not finalized).

### 3.4 `spin_for`

```cpp
inline void spin_for(std::chrono::nanoseconds dt)
{
    detail::LxContext::instance().spin_for(dt);
}
```

- Spin the executor for a bounded duration `dt`.
- Useful when integrating ROS with existing timing loops.

---

## 4. Internal Context (`lx_context.hpp`)

The context class is internal, but it defines the execution model:

```cpp
namespace lxros {
namespace detail {

class LxContext {
public:
    static LxContext& instance();
    // methods (init, spin, spin_some, spin_for, register_node, ensure_init, ...)
};

inline void register_node(const std::shared_ptr<rclcpp::Node>& node);
inline void ensure_init();

} // namespace detail
} // namespace lxros
```

### 4.1 Responsibilities

- Own the global `rclcpp::Executor` (likely a `MultiThreadedExecutor`).
- Ensure `rclcpp::init` is called exactly once (`ensure_init()`).
- Register nodes into the executor (`register_node()`).
- Provide spin primitives used by `lxros::run`, `lxros::spin_some`, `lxros::spin_for`.

The precise public methods of `LxContext` are not yet fixed; use only the top-level functions from `lxros.hpp` in user code.

---

## 5. Publisher Wrapper (`lxros::Publisher`)

From `lx_node.hpp`:

```cpp
namespace lxros {

template<class Msg>
class Publisher {
public:
    using RclPublisher     = rclcpp::Publisher<Msg>;
    using RclPublisherPtr  = std::shared_ptr<RclPublisher>;
    using WeakRclPublisher = std::weak_ptr<RclPublisher>;

    Publisher() = default;
    explicit Publisher(const WeakRclPublisher& weak_pub);

    // ROS1-style API
    void publish(const Msg& msg) const;

    // Escape hatch
    RclPublisherPtr raw() const;

    explicit operator bool() const;

private:
    WeakRclPublisher weak_pub_;
};

} // namespace lxros
```

### 5.1 Semantics

- `publish(const Msg&)`: forwards to the underlying `rclcpp::Publisher<Msg>::publish`.  
  If the underlying publisher has expired (node destroyed), the call is a no-op.

- `raw()`: returns a `shared_ptr` to the underlying `rclcpp::Publisher<Msg>`, or `nullptr` if expired.

- `operator bool()`: true if the underlying publisher is still valid.

Instances are created via `LxNode::pub<Msg>(...)` (see next section).  
Users do not construct `Publisher` directly.

---

## 6. Subscription Wrapper (`lxros::Subscription`)

From `lx_node.hpp`:

```cpp
namespace lxros {

template<class Msg>
class Subscription {
public:
    using RclSubscription     = rclcpp::Subscription<Msg>;
    using RclSubscriptionPtr  = std::shared_ptr<RclSubscription>;
    using WeakRclSubscription = std::weak_ptr<RclSubscription>;

    Subscription() = default;
    explicit Subscription(const WeakRclSubscription& weak_sub);

    RclSubscriptionPtr raw() const;
    explicit operator bool() const;

private:
    WeakRclSubscription weak_sub_;
};

} // namespace lxros
```

### 6.1 Semantics

- Wraps a `rclcpp::Subscription<Msg>` in a weak pointer.
- `raw()`: returns a `shared_ptr` to the underlying subscription, or `nullptr` if expired.
- `operator bool()`: true iff the subscription is still alive.

Instances are created via `LxNode::sub<Msg>(...)`.

---

## 7. Node Wrapper (`lxros::LxNode`)

From `lx_node.hpp`:

```cpp
namespace lxros {

class LxNode {
public:
    using RclNodePtr = std::shared_ptr<rclcpp::Node>;

    LxNode() = delete;

    explicit LxNode(const std::string& name);
    LxNode(const std::string& name, const std::string& ns);
    LxNode(const std::string& name, const rclcpp::NodeOptions& options);

    static LxNode from_existing(const RclNodePtr& node);

    // Copy/move: all copies share same underlying rclcpp::Node
    LxNode(const LxNode&) = default;
    LxNode(LxNode&&) noexcept = default;
    LxNode& operator=(const LxNode&) = default;
    LxNode& operator=(LxNode&&) noexcept = default;

    // Basic info
    std::string name() const;
    std::string namespace_() const;
    rclcpp::Logger logger() const;

    // Escape hatch
    RclNodePtr rcl_node() const;
    bool valid() const;

    // Publisher helper
    template<class Msg>
    Publisher<Msg> pub(const std::string& topic,
                       std::size_t queue_size = 10);

    // Subscription helpers
    //   Callback: void(const Msg&)
    template<class Msg, class Callback>
    Subscription<Msg> sub(const std::string& topic,
                          Callback&& cb,
                          std::size_t queue_size = 10);

    //   Member function callback: void T::fn(const Msg&)
    template<class Msg, class T>
    Subscription<Msg> sub(const std::string& topic,
                          void (T::* memfn)(const Msg&),
                          T* obj,
                          std::size_t queue_size = 10);

    // (timer(), service(), action helpers will be added later)

private:
    explicit LxNode(const RclNodePtr& node);

    RclNodePtr node_;

    // Keep pubs/subs/timers alive for the lifetime of this node
    std::vector<rclcpp::PublisherBase::SharedPtr>    publishers_;
    std::vector<rclcpp::SubscriptionBase::SharedPtr> subscriptions_;
    std::vector<rclcpp::TimerBase::SharedPtr>        timers_;
};

} // namespace lxros
```

### 7.1 Construction

- `LxNode(const std::string& name)`  
- `LxNode(const std::string& name, const std::string& ns)`  
- `LxNode(const std::string& name, const rclcpp::NodeOptions& options)`

Each constructor:

- calls `detail::ensure_init()` to ensure `rclcpp` is initialized;  
- creates a `std::shared_ptr<rclcpp::Node>`;  
- registers that node into the global context (`detail::register_node(node_)`).

`LxNode::from_existing` wraps an already created `rclcpp::Node` and registers it in the same way.

### 7.2 Introspection

- `name()`: `node_->get_name()`  
- `namespace_()`: `node_->get_namespace()`  
- `logger()`: `node_->get_logger()`  
- `rcl_node()`: returns the underlying `std::shared_ptr<rclcpp::Node>`  
- `valid()`: checks that `node_` is non-null

### 7.3 Publisher helper

```cpp
template<class Msg>
Publisher<Msg> pub(const std::string& topic,
                   std::size_t queue_size = 10)
{
    auto pub = node_->create_publisher<Msg>(topic, queue_size);

    // Keep it alive for the lifetime of this node
    publishers_.push_back(pub);

    // Wrap it with a weak_ptr for the user-facing Publisher
    return Publisher<Msg>(pub);
}
```

- Creates a `rclcpp::Publisher<Msg>` with a simple queue size.  
- Stores the publisher in `publishers_` to keep it alive.
- Returns a `lxros::Publisher<Msg>` wrapper.

### 7.4 Subscription helpers

#### Generic callable

```cpp
template<class Msg, class Callback>
Subscription<Msg> sub(const std::string& topic,
                      Callback&& cb,
                      std::size_t queue_size = 10)
{
    auto wrapper_cb =
        [fn = std::forward<Callback>(cb)](const std::shared_ptr<Msg> msg) {
            fn(*msg);
        };

    auto sub = node_->create_subscription<Msg>(topic, queue_size, wrapper_cb);

    // Keep it alive
    subscriptions_.push_back(sub);

    return Subscription<Msg>(sub);
}
```

- Accepts any callable `cb` such that `cb(const Msg&)` is valid.  
- Internally, wraps the callback to adapt from `std::shared_ptr<Msg>` to `const Msg&`.  
- Keeps the subscription alive via `subscriptions_`.

#### Member function callback

```cpp
template<class Msg, class T>
Subscription<Msg> sub(const std::string& topic,
                      void (T::* memfn)(const Msg&),
                      T* obj,
                      std::size_t queue_size = 10)
{
    auto wrapper =
        [obj, memfn](const Msg& msg) {
            (obj->*memfn)(msg);
        };

    return sub<Msg>(topic, std::move(wrapper), queue_size);
}
```

- Convenience for binding a member function of a class instance.  
- Equivalent to calling the generic `sub` with a lambda.

Example:

```cpp
class Listener {
public:
    void cb(const std_msgs::msg::String& msg) {
        std::cout << "heard: " << msg.data << std::endl;
    }
};

Listener listener;
lxros::LxNode node("listener");
node.sub<std_msgs::msg::String>("chatter", &Listener::cb, &listener, 10);
```

---

## 8. Implemented vs Still To Do (C++)

### 8.1 Implemented

- **Global context interaction**
  - `lxros::init(int&, char**)`
  - `lxros::run()`
  - `lxros::spin_some()`
  - `lxros::spin_for(std::chrono::nanoseconds)`

- **Context internals (partial)**
  - `lxros::detail::LxContext::instance()` singleton
  - `lxros::detail::ensure_init()` to initialize `rclcpp`
  - `lxros::detail::register_node(std::shared_ptr<rclcpp::Node>)`
  - basic executor registration logic (implied)

- **Node wrapper**
  - `lxros::LxNode` constructors and `from_existing`
  - basic node introspection (`name()`, `namespace_()`, `logger()`, `rcl_node()`, `valid()`)
  - lifetime tracking for publishers, subscriptions, timers

- **Publisher and Subscription wrappers**
  - `lxros::Publisher<Msg>` with `publish`, `raw`, `operator bool`
  - `lxros::Subscription<Msg>` with `raw`, `operator bool`
  - `LxNode::pub<Msg>(...)` and `LxNode::sub<Msg>(...)` helpers
  - member-function subscription helper

### 8.2 Still To Do / Planned

- **Context**
  - Finalize `LxContext` public API (constructor, shutdown, configuration)
  - Document executor type and threading model explicitly
  - Add explicit `shutdown()` and potential `ok()` wrapper

- **LxNode**
  - Logging convenience methods: `info`, `warn`, `error`, `debug` (similar to the Python API)
  - Timer helper: `timer(period, callback)`
  - Service helpers: server and synchronous/asynchronous client wrappers
  - Action server and client helpers
  - QoS configuration utilities (beyond simple queue size)
  - Namespaces and remapping support beyond bare topic strings

- **General**
  - More examples (multi-node programs, parameter usage, services, actions)
  - Unit tests for `LxNode`, `Publisher`, `Subscription`, and the context
  - Clear interaction patterns between Python and C++ LxROS in the same system

---

Next recommended page: [[Design Notes]] (to explain the executor model, lifetime rules, and how the Python and C++ APIs mirror each other).
