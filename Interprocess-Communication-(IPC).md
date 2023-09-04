# Independent Process, Cooperating Process

- `Independent Process`: does not share any data with other processes.
- `Cooperating Process`: can affect or be affected by the other processes.

> Clearly, any process that shares data with other processes is a cooperating process.

Why provide an environment that allows process cooperation:
1. Information Sharing: concurrent access to information.
2. Computation Speedup: break into subtasks, run in parallel.
3. Modularity: divide system functions into seperate processes or threads.

# Interprocess Communication (IPC)

Cooperating process requires an interprocess communication.

- Allow process to exchange data.
- Send and recieve data to each other.

# IPC in Shared-Memory Systems

A `shared-memory` system is faster than `message-passing`.

Normally, the operating system tries to prevent access overlapping between two or more processes; shared memory requires to remove this restriction.

These are belong to processes, not the operating system:
- the **form** of the data
- the **location**
- responsibility of ensuring that there is **no writing on the same location simultaniously**

# IPC in Message-Passing Systems

A message-passing system is useful for exchanging small amount of data.

Also, it is easier to implement in a distributed system.