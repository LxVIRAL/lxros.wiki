# Design Notes

These notes explain the design choices behind LxROS.  
They describe the execution model, context architecture, lifetime rules, and the intended symmetry between the Python and C++ APIs.

For user-facing documentation, see:
- [[LxROS Overview|Home]]
- [[Python API]]
- [[C++ API|Cpp API]]

---

# 1. Goals

LxROS reduces the amount of code required to write standard ROS 2 nodes.  
The design is guided by four principles:

1. **Minimal abstraction**  
   - The user should always see ROS 2 semantics clearly.  
   - LxROS removes boilerplate, not concepts.

2. **Transparent fallback**  
   - Users can always access the underlying `rclpy::Node` or `rclcpp::Node`.  
   - No functionality is hidden or blocked.

3. **Unified execution model**  
   - All nodes created via LxROS are placed in a single context and executor.  
   - For multi-context systems, users can explicitly create contexts.

4. **Symmetry between Python and C++**  
   - The two APIs follow the same conceptual model.  
   - A student can move between languages without learning new patterns.

---

# 2. LxContext

A context in LxROS encapsulates:

- the ROS client library (Python: `rclpy`; C++: `rclcpp`)  
- an executor (`MultiThreadedExecutor`)  
- a registry of `LxNode` instances  
- lifetime management for shutdown  

The context is a **singleton by default** but can be created manually.

Leading motivations:

### 2.1 Automatic Initialization

Beginners frequently forget to call `rclcpp::init(...)` or `rclpy.init()`.  
LxROS ensures initialization:

- Python: `LxContext.__init__()` calls `rclpy.init()` if needed.  
- C++: `ensure_init()` is invoked when constructing the first node.  

### 2.2 Shared Executor

A single executor simplifies:

- spinning  
- background callbacks  
- interaction between many nodes  

Programs that require multiple executors can instantiate multiple contexts.

### 2.3 Automatic Shutdown

Many ROS 2 scripts exit without calling shutdown.  
LxROS guarantees cleanup at process exit:

- Python uses `atexit.register`  
- C++ will provide a `context.shutdown()` call when API is completed  

This prevents crashes from "shutdown already called" patterns.

---

# 3. Execution Model

### 3.1 Default Model

All nodes share one executor.  
This mirrors the most common usage in simple ROS 2 scripts.

- Python: `lx.spin()` and `lx.spin_once()` operate on the default context.  
- C++: `lxros::run()` and `lxros::spin_some()` operate on the global context.

### 3.2 Why a MultiThreadedExecutor?

It allows:

- independent callbacks on multiple subscriptions  
- timer callbacks running in parallel  
- simultaneous service calls  
- straightforward scalability to multi-node programs  

The alternative (SingleThreadedExecutor) is simpler but too restrictive for general teaching.

### 3.3 Option for Manual Control

The user can:

- create a custom context  
- spin the executor manually  
- run in mixed architectures (e.g., integrate ROS into a control loop)

Example (Python):

```python
ctx = lx.LxContext()
node1 = ctx.create_node("a")
node2 = ctx.create_node("b")

while ctx.ok:
    ctx.spin_once(0.05)
```

Future C++ API will expose a similar pattern.

---

# 4. Node Wrapper (LxNode)

The node wrapper exposes a reduced surface:

- `pub()` → create publishers  
- `sub()` → create subscribers  
- `timer()` (Python implemented; C++ pending)  
- `service()` and `service_client()` (Python implemented; C++ pending)  
- `declare_param()` + `get_param()`  
- logging helpers  

The guiding principle is:

**Avoid hiding the underlying `Node`, but remove the repetitive parts.**

### 4.1 Why wrap instead of subclass?

Subclassing `rclcpp::Node` is idiomatic in C++ but not in Python.  
LxROS uses a consistent approach in both languages: composition, not inheritance.

Advantages:

- users still access the raw node when needed  
- wrappers are thin and easy to reason about  
- lifetime management is explicit  

---

# 5. Message Construction Philosophy

In Python:

```python
pub.publish(data="hello")
```

Constructs a message by:

1. creating an instance of `msg_type()`  
2. setting attributes from keyword arguments  
3. publishing

This is a deliberate design choice:

### 5.1 Benefits

- removes verbose message boilerplate in teaching scenarios  
- encourages discovery of message fields via code completion  
- still allows passing a fully constructed message for advanced cases

### 5.2 In C++

Automatic field construction is not replicated: C++ is static and explicit.  

The C++ philosophy stays conservative:

```cpp
std_msgs::msg::String msg;
msg.data = "...";
pub.publish(msg);
```

C++ convenience might expand, but **not** at the cost of obscuring type safety.

---

# 6. Callback Design

### 6.1 Python: Type Inference

Python subscribers infer the message type using callback annotations:

```python
def cb(msg: String):
    ...
node.sub("topic", callback=cb)
```

This reduces errors from forgetting to pass the message type.  
If the annotation is missing, LxROS raises a clear error.

### 6.2 C++: Static Simplicity

C++ requires explicit template instantiation:

```cpp
node.sub<std_msgs::msg::String>("topic", cb);
```

The design keeps the C++ API simple and predictable.

---

# 7. Lifetime Rules

### 7.1 Why store publishers/subscriptions inside the node?

In both ROS 1 and ROS 2, publishers and subscriptions are reference-counted.  
If a publisher goes out of scope, it is destroyed, often unexpectedly.

LxROS stores:

- publishers  
- subscriptions  
- timers  

inside the `LxNode` to guarantee lifetime.

This avoids a common failure mode where beginners accidentally let a publisher go out of scope.

---

# 8. Actions

Action servers and clients are **not yet implemented** in either Python or C++.  
They will follow this philosophy:

- one-line action server creation  
- one-line client request  
- predictable and minimal callback signatures  
- wrapping `rclpy.action` or `rclcpp_action` while exposing raw objects if needed

Actions are planned but require careful design to avoid hiding complexity.

---

# 9. Remapping Strategy

Remapping is not implemented yet.  
The intended design is:

- follow ROS 2 remapping semantics  
- optionally provide a ROS 1–style shortcut syntax:

Python:

```python
lx.init_node("node", remaps={"foo": "bar"})
```

C++:

```cpp
lxros::LxNode node("node", {{"foo", "bar"}});
```

This requires extensions to context initialization and node constructors.

---

# 10. Educational Philosophy

LxROS exists primarily to:

- accelerate onboarding of robotics students  
- simplify teaching labs  
- reduce cognitive overhead in ROS 2 assignments  
- allow researchers to build small prototypes quickly  
- minimize distracting boilerplate  

A typical lab exercise becomes:

```python
node = lx.init_node("controller")
node.sub("joint_states", JointState, cb)
cmd_pub = node.pub("command", Float64)
lx.spin()
```

This reduces code volume and allows students to focus on algorithms and robot behavior.

---

# 11. Future Directions

Planned extensions:

- full C++ symmetry with Python services, timers, actions  
- QoS presets (`sensor_data`, `latched`, `best_effort`, etc.)  
- launch utilities  
- node groups and optional per-node executors  
- remapping  
- lifecycle nodes  
- metrics and debugging helpers (e.g., message-rate counters)  

The long-term goal is to keep LxROS simple and small, avoiding feature creep, while maintaining a consistent and predictable API surface.

---

Next recommended page: [[Examples]].
