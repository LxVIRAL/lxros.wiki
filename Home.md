# LxROS Overview 
LxROS is a lightweight interface layer for ROS 2. 
It reduces boilerplate in Python and C++, allowing students and researchers to create functional ROS nodes with minimal code. 

The goal is practical: streamline early prototyping while keeping full access to underlying ROS 2 APIs. LxROS keeps the core ROS model unchanged. It simply exposes a concise interface for: 
- Node creation 
- Publishers 
- Subscribers 
- Timers 
- Services and service clients 
- Shared executors and context management 

Separate pages describe the APIs in detail: 
- [[Python API]] 
- [[C++ API|Cpp API]] 
- [[Launch Helpers]]
- [[Design Notes]] 
--- 
## Concept 
ROS 2 provides a powerful but verbose programming model. Creating nodes, wiring publishers and subscribers, and configuring executors requires several steps. 
LxROS wraps this into simple patterns: 
```python 
node = lx.init_node("example") 
node.sub("in", String, cb) 
pub = node.pub("out", String) 
pub.publish(data="hello") 
lx.spin() 
``` 

The C++ side mirrors this philosophy. 
### Key ideas 
- One-line node creation 
- One-line publisher/subscriber declarations 
- Automatic message construction (`pub.publish(data="…")`) 
- Type inference for Python subscribers (optional) - Shared executor for all nodes 
- Full compatibility with the underlying ROS node 
--- 
## Architecture Summary 
### LxContext 
A context encapsulates: 
- the ROS 2 client library 
- a multithreaded executor 
- a registry of active nodes
A default global context is created on demand. 

### LxNode 
A thin wrapper around a ROS 2 node. It provides convenience functions for publishers, subscribers, timers, services, and parameters, while exposing the raw node if deeper interaction is needed. 

--- 
## What Is Implemented (Python) 
### Core 
- `LxContext` with multi-threaded executor 
- Default global context 
- Automatic shutdown on exit 

### Nodes 
- `init_node()` 
- Logging helpers 
- Access to underlying rclpy node 

### Publishers 
- One-line publisher creation 
- Automatic message construction 
- Simplified QoS configuration 

### Subscribers 
- One-line subscriber creation 
- Optional type inference 

### Services 
- One-line service creation 
- Synchronous service clients 

### Timers 
- `node.timer(...)` 

### Spinning 
- `lx.spin()` 
- `lx.spin_once()` 
- `lx.ok()` 
- `lx.sleep()` 

### Parameters 
- `declare_param()` 
- `get_param()` with optional type casting 

--- 

## What Is Implemented (C++) 
- Basic context and node wrappers 
- Publisher and subscriber helpers 
- Logging helpers 
- Header-only prototype 
- Executor integration 

--- 

## Still To Do 
### Python 
- Action servers and clients 
- QoS presets 
- Remapping helpers 
- Launch helpers 
- Extended examples 

### C++ 
- Action wrappers 
- Simplified memory helpers 
- Non-header-only variant 
- Namespace remapping 
- API symmetry with Python 

### General 
- Tutorials 
- Example packages 
- Teaching-oriented documentation 
- Release packaging 

--- 
## Next Pages 
- [[Python API]] 
- [[C++ API|Cpp API]] 
- [[Design Notes]] 
- [[Examples]]