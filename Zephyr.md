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
### benifits
* no race condition: operations are processed serially by a single fiber
* Microkernel operations have minimal impact on interrupt latency. (qinghui: 与freertos相比，freertos做同样的操作虽然不用swap到_k_server之类的fiber，但它需关中断。这里的意思就是这样：没有关中断)
* The microkernel server can easily decompose complex operations into two or more simpler operations by creating additional command packets and queueing them on the command stack.(qinghui: 可以把复杂操作拆分成一个个command，一步一步在_k_server里做，降低复杂度)
* save stack space: 与把所有操作都挤在一个函数里相比，这么做可以把压力分散给_k_server，这样节省每个task的stack size
# Task Services
* The kernel automatically starts a task during system initialization if the task belongs to the EXE task group, for example:  
```
public task is defined in *.mdef:
	% TASK NAME                     PRIO ENTRY           STACK GROUPS
	% ================================================================
	  TASK TASKA                     6   main_task       2048    [EXE]

private task is defined in source file:
	DEFINE_TASK(PRIV_TASK, 10, priv_task_main, 800, EXE);
 ```
* A task that is not started automatically must be started by another task using `task_start()`.
* The nanokernel’s scheduler permits the current task to execute only when no fibers or ISRs are available to execute; fiber and ISR executions always take precedence. (fiber优先级高于task)
## Scheduling Algorithm
* always selects the **highest priority** executable task to be the current task. When multiple executable tasks of the same priority are available, the scheduler chooses the one that has been **waiting longest**.
## Task Groups
* This simplifies the work required to start related tasks, to suspend and resume them, or to abort them.
* EXE, SYS, FPU, SSE
# Device Driver Model
1. define **xxx_api.h**, define the API of this driver:
```C
/**
 * @cond INTERNAL_HIDDEN
 *
 * These are for internal use only, so skip these in
 * public documentation.
 */
typedef int (*i2c_api_suspend_t)(struct device *dev);
typedef int (*i2c_api_resume_t)(struct device *dev);

struct i2c_driver_api {
	i2c_api_suspend_t suspend;
	i2c_api_resume_t resume;
};
```
2. define device object, it is grouped to a *special section*
```C
/**
 * @def DEVICE_AND_API_INIT_PM
 *
 * @brief Create device object and set it up for boot time initialization,
 * with the options to set driver_api and device_pm_ops.
 *
 * @details This macro defines a device object that is automatically
 * configured by the kernel during system initialization. This driver_api
 * and device_pm_ops are also be set here.
 *
 * @param device_pm_ops Address to the device_pm_ops structure of the driver.
 *
 * \see DEVICE_AND_API_INIT() for description on other parameters.
 */

#define DEVICE_AND_API_INIT_PM(dev_name, drv_name, init_fn, device_pm_ops, \
			       data, cfg_info, level, prio, api) \
	\
	static struct device_config __config_##dev_name __used \
	__attribute__((__section__(".devconfig.init"))) = { \
		.name = drv_name, .init = (init_fn), \
		.dev_pm_ops = (device_pm_ops), \
		.config_info = (cfg_info) \
	}; \
	\
	struct device (__device_##dev_name) __used \
	__attribute__((__section__(".init_" #level STRINGIFY(prio)))) = { \
		 .config = &(__config_##dev_name), \
		 .driver_api = api, \
		 .driver_data = data \
	}

```
3. the init_func for each driver will be called during 1st task start  
(qinghui:也可在init_fn内设置api object)
# Code Analysis (Zephyr 1.5, cortex-m)
## Boot 1 (assembly)
1. entry point is `arch/arm/core/cortex_m/reset.S`, `__reset` function.
2. mask irq by setting #_EXC_IRQ_DEFAULT_PRIO to **BASEPRI**
3. switch to **PSP** instead of **MSP** during boot (why?)
4. `b _PrepC` to jump to C enviroment
## Boot 2 (C)
1. if not XIP, relocate vector table
2. zero `bss` section
3. copy `data` section
4. call `_Cstart` func
	1. nano_init
		1. NVIC set each irq priority to *_EXC_IRQ_DEFAULT_PRIO*
		2. create idle thread with `_new_thread`, entry func is `_main`
		3. `nanoArchInit`:
			1. PSP -> MSP
			2. system exceptions setup (priority and enable, PendSV(0xff), SVC(0x01))
			3. fault init
			4. cpu idle init
	2. do `PRIMARY` level sys init
	3. `_nano_fiber_swap`, switch to idle task, entry function is `_main`
		1. irq_lock()
		2. `_Swap()`: `arch/arm/core/swap.S`
			1. store intlock key (BASEPRI) to current->basepri
			2. `svc 0` -> `__svc` -> `__pendsv`, pendsv handles context switches
5. if nanokernel, `_main()` runs in task context (kernel/nanokernel/nano_init.c)
	1. do `SECONDARY` level sys init
	2. do `NANOKERNEL` level sys init
	3. do `APPLICATION` level sys init
	4. calling `main()`
6. if microkernel, `_main()` is replaced with the microkernel version (kernel/microkernel/k_init.c)
	1. do `SECONDARY` level sys init
	2. do `NANOKERNEL` level sys init
	3. start `_k_server` fiber
	3. do `MICROKERNEL` level sys init
	4. start `_app_init` task by sending command `_APP_INIT` to `_k_server`, which starts all `EXE_GROUP` tasks
	5. this init task enter `_k_kernel_idle()`, which means this is the idle task actually
## Schedule Algrithm in PendSV
The scheduling algorithm is simple: schedule the head of the runnable fibers list (_nanokernel.fiber). If there are no runnable fibers, then schedule the task (_nanokernel.task). The `_nanokernel.task` field will never be NULL.
