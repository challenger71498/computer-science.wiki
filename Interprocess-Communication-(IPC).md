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

## Producer-Consumer Problem

> TBD, from my opinion this should be written to a seperated page.

# IPC in Message-Passing Systems

A message-passing system is useful for exchanging small amount of data.

Also, it is easier to implement in a distributed system.

## Naming

### Direct Communication

Processes that wants to communicate must **explicity** name the recipient or sender.

An addressing could be symmetry or asymmetry:
- `Symmetry`: sender and received process must name the other to communicate.
- `Asymmetry`: only the sender names the recipient.

> In direct communication, if the pid of the process has heen changed, all other dependent process definitions are must also be changed, which is undesirable.

### Indirect Communication

The messages are sent to nad received from `mailboxes` or `ports`.

> A mailbox may be owned either by a **process** or by the **operating system**.

## Synchronization

- `Blocking` (`Synchronous`): A process must wait until the execution is finished.
- `Nonblocking` (`Asynchronous`): A process may continue even if the execution is not finished.

> NOTE: On the internet, they classify blocking-nonblocking and sync-async as different. But the context in the book seems like both are the same. I'll look further on this later..

- `Blocking Send`: sending process is **blocked** until the message is received.
- `Nonblocking Send`: sends the message and resumes operation.
- `Blocking Receive`: receiver blocks until a message is available.
- `Nonblocking Receive`: receiver retrieves a vaild message or null.

## Buffering

- `Zero Capacity`: the sender must block until the recipient recieves the message.
- `Bounded Capacity`: the sender may send until the queue is full; recipient gets the message from the queue.
- `Unbounded Capacity`: the sender may send as many as it can; it never blocks.

Zero capacity is referred as `No Buffering`, the others are referred as `Automatic Buffering`.

# Examples of IPC Systems

> In my opinion, `pipe` is the most important thing in this chapter. Although the book demonstrates the pipe at last, I have brought it to the first. The rest of those are optional; you may read if you have an interest in.

## Pipes

TBD

### Ordinary Pipes

### Named Pipes

## POSIX Shared Memory

- `shm_open()`: creates a shared-memory object.
- `ftruncate()`: configures the size of the object in bytes.
- `mmap()`: establishes a memory-mapped containg the shared-memory object.
- `shm_unlink()`: removes a shared-memory object.

## Mach Message Passing

> Mach is included in the macOS and iOS operating systems.

- `Tasks`: similar to process but have multiple threads of control and fewer associated resources.
- `Messages`: carries out the most of communication on March, including intertask commuincation.

### Port

In short, a `port` is Mach version of the mailbox.

- Port is unidirectional; for two-way communication, a response is sent to a seperate `reply port`.
- Each port may have multiple senders, but only **one** receiver.

### Port Rights

`Port Rights` identifies the capabilities nessary for a task to interact with the port.

Ownership of port rights is at the task level; all threads belonging to the same task share the same port rights.

### Special Ports

- `Task Self Port`: the kernel has receive rights to this; allows a task to send messages to the kernel.
- `Notify Port`: the kernel send notifications to here.
- `Bootstrap Port`: allows a task to register a port it has created with a system-wide `bootstrap server`.
  -  Once a port has been registered, other tasks can look up the port in this registry and obtain rights for sending.

### Messages

Mach messages contain the following two fields:
- Fixed-size message header: containing metadata of the message, such as size, source, destination, etc.
- Variable-sized body

- `Simple`: contains ordinary, unstructured user data.
- `Complex`: may contain pointers to memory locations, can be used for transferring port rights.

Functions of Mach messaage API are:
- `mach_msg()`: sending and receiving messages.
- `mach_msg_trap()`: system call to Mach kernel.
- `mach_msg_overwrite_trap()`: handles the actual passing of the message.

> The major problem wiht message systems has generally been poor performance caused by copying of messages from the sender's port to the receiver's port.
>
> The Mach message system attepts to avoid this by using virtual-memory-management techniques.
>
> Mach **maps** the address space containing the sender's message into the receiver's address space, make the message never actually copied.
>
> This technique provides a large performance boost but works only for intrasystem messages.

## Windows

TBD