
# Python API

This page documents the Python interface of LxROS.

For an overview of the project, see:
- [[LxROS Overview|Home]]

For C++ bindings, see:
- [[C++ API|Cpp API]]

---

## 1. Quickstart

### 1.1 Minimal talker

```python
#!/usr/bin/env python3
import lxros as lx
from std_msgs.msg import String

def main():
    node = lx.init_node("talker")
    pub = node.pub("chatter", String)

    i = 0
    while lx.ok():
        pub.publish(data=f"hello {i}")
        node.info("published: hello %d", i)
        i += 1
        lx.sleep(0.5)

    # when the process exits, context shuts down

if __name__ == "__main__":
    main()
```

### 1.2 Minimal listener

```python
#!/usr/bin/env python3
import lxros as lx
from std_msgs.msg import String

def callback(msg: String):
    print("heard:", msg.data)

def main():
    node = lx.init_node("listener")
    node.sub("chatter", callback=callback)
    lx.spin()

if __name__ == "__main__":
    main()
```

---

## 2. Module Overview

The main Python entry point is:

```python
import lxros as lx
```

The public API includes:

- `lx.init_node(...)`  
- `lx.get_context()`  
- `lx.ok()`  
- `lx.spin()`  
- `lx.spin_once()`  
- `lx.sleep()`  
- `lx.LxContext`  
- `lx.LxNode`  

Internally, the implementation uses `rclpy`, a `MultiThreadedExecutor`, and wrapper classes for publishers, subscriptions, and services.

---

## 3. Top-Level Functions

### 3.1 `init_node`

```python
lx.init_node(
    name: str,
    *,
    namespace: Optional[str] = None,
    context: Optional[LxContext] = None,
    args: Optional[list[str]] = None,
    **kwargs,
) -> LxNode
```

Create an `LxNode` and register it into a context.

- If `context` is `None`, the default global context is used.
- `args` are forwarded to `rclpy.init()` on first use (subsequent calls ignore `args`).
- `kwargs` are forwarded to the underlying `rclpy.node.Node` constructor (e.g., parameters, options).

Typical usage:

```python
node = lx.init_node("my_node")
```

### 3.2 `get_context`

```python
lx.get_context() -> LxContext
```

Return the default global `LxContext`.  
Creates it lazily if it does not exist yet.

### 3.3 `ok`

```python
lx.ok() -> bool
```

Return `True` if the ROS client library is initialized and not shut down (`rclpy.ok()`).

### 3.4 `spin`

```python
lx.spin(context: Optional[LxContext] = None) -> None
```

Spin the executor of the given `context`, or the default context if `None`.  
This call blocks and processes callbacks for all nodes registered in that context.

```python
node = lx.init_node("listener")
# set up subscriptions
lx.spin()
```

### 3.5 `spin_once`

```python
lx.spin_once(timeout: float = 0.0, context: Optional[LxContext] = None) -> None
```

Run one iteration of the executor.  
If `timeout` is 0, this is effectively non-blocking.

Useful for integrating ROS spinning into an external loop:

```python
while lx.ok():
    # do other work
    lx.spin_once(timeout=0.01)
```

### 3.6 `sleep`

```python
lx.sleep(seconds: float) -> None
```

Simple wrapper around `time.sleep(seconds)`.  
It does not depend on ROS time or `rclpy.Rate`.

---

## 4. `LxContext`

```python
class LxContext:
    def __init__(
        self,
        *,
        executor: Optional[Executor] = None,
        args: Optional[list[str]] = None,
    ) -> None:
        ...
```

A context owns:

- the ROS 2 client library instance (via `rclpy`)  
- an `Executor` (by default `MultiThreadedExecutor`)  
- a list of registered `LxNode` instances  

A default global context is managed internally and shut down at process exit.

### 4.1 Constructor behaviour

- If `rclpy` is not initialized, `LxContext` calls `rclpy.init(args=args or sys.argv)`.
- If `executor` is not provided, a `MultiThreadedExecutor` is created.

### 4.2 Methods

```python
context.executor -> Executor
```

Return the underlying executor instance.

```python
context.create_node(
    name: str,
    *,
    namespace: Optional[str] = None,
    **kwargs,
) -> LxNode
```

Create an `LxNode`, register it into this context, and add the underlying `rclpy.Node` to the executor.  
`kwargs` are forwarded to `rclpy.node.Node`.

```python
context.register_node(node: LxNode) -> None
```

Register an existing `LxNode` with this context.  
Adds the node to the executor. Enforces unique node names within the context.

```python
context.unregister_node(node: LxNode) -> None
```

Remove the node from the context and from the executor.

```python
context.spin() -> None
```

Spin the executor until shutdown.  
Equivalent to `lx.spin(context)`.

```python
context.spin_once(timeout_sec: Optional[float] = None) -> None
```

Run one iteration of the executor with optional timeout.

```python
context.shutdown() -> None
```

- Remove all nodes from the executor  
- Clear the node registry  
- Call `rclpy.shutdown()` if ROS is still active  

The default global context is automatically shut down at process exit via `atexit`.

---

## 5. `LxNode`

```python
class LxNode:
    def __init__(
        self,
        name: str,
        *,
        context: LxContext,
        namespace: Optional[str] = None,
        **kwargs,
    ) -> None:
        ...
```

Thin wrapper around `rclpy.node.Node`.

### 5.1 Core properties

```python
node.name       # -> str
node.namespace  # -> str
node.rclpy_node # -> rclpy.node.Node
node.context    # -> LxContext
```

Use `node.rclpy_node` if you need direct access to `rclpy` features not wrapped by LxROS.

### 5.2 Logging

```python
node.logger  # underlying rclpy logger

node.info(msg: str, *args)  -> None
node.warn(msg: str, *args)  -> None
node.error(msg: str, *args) -> None
node.debug(msg: str, *args) -> None
```

These behave like `printf`-style logging: if `args` are provided, `msg % args` is computed before logging.

Example:

```python
node.info("connected to %s:%d", host, port)
```

---

## 6. Publishers

### 6.1 Creating a publisher

```python
pub = node.pub(
    topic: str,
    msg_type: Any,
    *,
    qos: Optional[Any] = None,
    queue_size: int = 10,
    name: Optional[str] = None,
) -> LxPublisher
```

- `topic`: name of the topic  
- `msg_type`: ROS message type (e.g., `std_msgs.msg.String`)  
- `qos`: either:
  - `None` → creates a `QoSProfile` with `depth=queue_size`  
  - `int` → same as above  
  - `QoSProfile` instance → used directly  
- `queue_size`: used when building a default QoS profile  
- `name`: reserved for future use, currently ignored  

Example:

```python
from std_msgs.msg import String

pub = node.pub("chatter", String)
```

### 6.2 `LxPublisher`

```python
class LxPublisher:
    @property
    def topic(self) -> str: ...
    @property
    def msg_type(self) -> Any: ...
    @property
    def raw(self) -> Any: ...
    def publish(self, msg: Any = None, **fields: Any) -> None: ...
```

- `topic`: topic name  
- `msg_type`: message type class  
- `raw`: underlying `rclpy.Publisher`  

#### `publish`

Two usage modes:

1. Pass a fully constructed message:

   ```python
   msg = String()
   msg.data = "hello"
   pub.publish(msg)
   ```

2. Construct from keyword fields:

   ```python
   pub.publish(data="hello")
   ```

LxROS will create `msg_type()` and set each attribute `k` to `v` for all `fields`.

---

## 7. Subscribers

### 7.1 Creating a subscription

```python
sub = node.sub(
    topic: str,
    msg_type: Optional[Any] = None,
    callback: Optional[Callable] = None,
    *,
    qos: Optional[Any] = None,
    queue_size: int = 10,
    name: Optional[str] = None,
) -> LxSubscription
```

- `topic`: name of the topic  
- `msg_type`: message type; if `None`, it may be inferred (see below)  
- `callback`: function called for each incoming message  
- `qos`, `queue_size`: interpreted as in `pub()`  
- `name`: reserved for future use  

`callback` must be provided.

### 7.2 Type inference

If `msg_type` is `None`, LxROS inspects the callback signature:

```python
def cb(msg: String):
    ...

node.sub("chatter", callback=cb)
```

The type annotation of the first parameter is used as the message type.  
If there is no annotation, a `TypeError` is raised and you must pass `msg_type` explicitly.

### 7.3 `LxSubscription`

```python
class LxSubscription:
    @property
    def topic(self) -> str: ...
    @property
    def raw(self) -> Any: ...
```

- `topic`: topic name  
- `raw`: underlying `rclpy.Subscription`  

---

## 8. Timers

```python
timer = node.timer(period_sec: float, callback: Callable[[], Any]) -> Any
```

Create a timer that calls `callback` every `period_sec` seconds.

Example:

```python
def tick():
    node.info("timer fired")

node.timer(1.0, tick)
```

The return value is the underlying `rclpy` timer object, which you usually do not need to store unless you want finer control.

---

## 9. Services

### 9.1 Service servers

```python
svc = node.service(
    name: str,
    srv_type: Any,
    handler: Callable[[Any], Any],
) -> LxService
```

- `name`: service name  
- `srv_type`: service type (e.g., `example_interfaces.srv.AddTwoInts`)  
- `handler`: user function: `response = handler(request)`  

`handler` receives an instance of `srv_type.Request`. It must return one of:

1. An instance of `srv_type.Response`:  
   its fields are copied into the framework-provided response.

2. A `dict`:  
   keys are field names, values are assigned to the response fields.

3. Any other object:  
   treated as the final response object and returned as-is.

Example:

```python
from example_interfaces.srv import AddTwoInts

def add_handler(req: AddTwoInts.Request) -> dict:
    return {"sum": req.a + req.b}

node.service("add_two_ints", AddTwoInts, add_handler)
```

### 9.2 `LxService`

```python
class LxService:
    @property
    def name(self) -> str: ...
    @property
    def raw(self) -> Any: ...
```

- `name`: service name  
- `raw`: underlying `rclpy.Service`  

---

## 10. Service Clients

```python
client = node.service_client(
    name: str,
    srv_type: Any,
) -> LxServiceClient
```

Create a synchronous service client.

### 10.1 `LxServiceClient`

```python
class LxServiceClient:
    @property
    def name(self) -> str: ...
    @property
    def srv_type(self) -> Any: ...
    @property
    def raw(self) -> Any: ...

    def call(
        self,
        request: Any = None,
        timeout: Optional[float] = None,
        **fields: Any,
    ) -> Any:
        ...
```

#### `call` behaviour

- If `request` is `None`, an instance of `srv_type.Request` is constructed and populated from `fields`:

  ```python
  resp = client.call(a=1, b=2)
  ```

- If `request` is provided, it is used directly:

  ```python
  req = AddTwoInts.Request()
  req.a = 1
  req.b = 2
  resp = client.call(req)
  ```

- The method waits for the service to become available (respecting `timeout` if given).  
- It spins the associated context using `spin_once()` until the future completes.  
- If the service is unavailable or an exception occurs, a `RuntimeError` or the underlying exception is raised.

---

## 11. Parameters

### 11.1 Declaring parameters

```python
node.declare_param(
    name: str,
    default: Any = None,
    descriptor: Any = None,
) -> Any
```

Forward to `node.declare_parameter(name, default_value=default, descriptor=descriptor)`.  
Returns the declared parameter object.

### 11.2 Getting parameters

```python
node.get_param(
    name: str,
    default: Any = None,
    type: Optional[type] = None,
) -> Any
```

- If the parameter is not declared, `default` is returned.  
- Otherwise, `value = node.get_parameter(name).value`.  
- If `type` is not `None`, LxROS attempts to cast the value to `type`:

  - On success, the cast value is returned.  
  - On failure, a `TypeError` is raised.

Example:

```python
node.declare_param("gain", 1.0)
gain = node.get_param("gain", type=float)
```

---

## 12. What Is Implemented vs Pending (Python)

### Implemented

- Global context management with `LxContext`  
- Automatic `rclpy.init()` and `shutdown`  
- `LxNode` wrapper for `rclpy.node.Node`  
- Logging helpers (`info`, `warn`, `error`, `debug`)  
- Publishers (`node.pub`, `LxPublisher.publish`)  
- Subscribers with optional type inference (`node.sub`)  
- Timers (`node.timer`)  
- Services (`node.service`) and synchronous clients (`node.service_client`)  
- Spinning helpers (`lx.spin`, `lx.spin_once`, `lx.ok`, `lx.sleep`)  
- Parameter helpers (`declare_param`, `get_param`)  

### Still to do

- Action server and client wrappers  
- Higher-level QoS presets (sensor-data, transient-local, etc.)  
- Remapping utilities (ROS 1–style remap syntax)  
- Convenience launch helpers and patterns  
- More error reporting and diagnostics  
- Extended examples and tutorials for teaching  

---

Next recommended page: [[C++ API|Cpp API]].
