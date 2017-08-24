# Kernel Fundamentals
## Multi-threading (execution contexts)
1. task: preemptible
2. fiber: task that not preemptible
3. interrupt
## Microkernel vs nanokernel
* microkernel is built on top of nanokernel
* nanokernel is limited to a single task
## Synchronization
### microkernel
* semaphore
* event: binary semaphore
* mutex: is a reentrant mutex with *priority inversion protection*
### nanokernel
* semaphore
## IPC
### microkernel
* FIFO: exchange fixed-size data items
* mailbox: exchange variable-size data items
* pipe: stream of bytes
### nanokernel
* FIFO: exchange variable-size data items
* LIFO: exchange variable-size data items
* stack: exchange **32-bit** data items in an asynchronous **first-in, first-out** manner.(like fifo)
## Microkernel Server (`_k_server()`)
### call sequence
1. The task creates a command packet, which contains the input parameters needed to carry out the desired operation.
2. The task queues the command packet on the microkernel server’s command stack. The kernel then preempts the task and schedules the microkernel server.
3. The microkernel server dequeues the command packet from its command stack and performs the desired operation. All output parameters for the operation, such as the return code, are saved in the command packet.
4. When the operation is complete the microkernel server attempts to fetch a command packet from its now empty command stack and becomes blocked. The kernel then schedules the requesting task.
5. The task processes the command packet’s output parameters to determine the results of the operation.
* no race condition: operations are processed serially by a single fiber
* Microkernel operations have minimal impact on interrupt latency. (qinghui: 与freertos相比，freertos做同样的操作虽然不用swap到_k_server之类的fiber，但它需关中断。这里的意思就是这样：没有关中断)
* The microkernel server can easily decompose complex operations into two or more simpler operations by creating additional command packets and queueing them on the command stack.(qinghui: 可以把复杂操作拆分成一个个command，一步一步在_k_server里做，降低复杂度)
* save stack space: 与把所有操作都挤在一个函数里相比，这么做可以把压力分散给_k_server，这样节省每个task的stack size
