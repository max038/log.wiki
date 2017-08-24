I use this page for my notes for FreeRTOS

# FreeRTOS Links
* [How FreeRTOS Works](http://www.freertos.org/implementation/main.html)
* [Web Site](http://www.freertos.org/index.html)
* [Coding Style](http://www.freertos.org/FreeRTOS-Coding-Standard-and-Style-Guide.html)

# What is an RTOS?
The scheduler in a Real Time Operating System (RTOS) is designed to provide a predictable (normally described as deterministic) execution pattern. This is particularly of interest to embedded systems as embedded systems often have real time requirements. A real time requirements is one that specifies that the embedded system must respond to a certain event within a strictly defined time (the deadline). **A guarantee to meet real time requirements can only be made if the behaviour of the operating system's scheduler can be predicted (and is therefore deterministic).**

* _[qinghui]_ Is there any scheduler for RTOS that is not **deterministic**? 

# Tasks
## FreeRTOS's Task States
* **Runing**: currently utilising the processor
* **Ready**: in run queue, but not currently occupy the processor
* **Blocked**: not in run queue, normally have a 'timeout' period
* **Suspended**: like *Blocked* state except it can not be woke up by event, this can be done by vTaskSuspend()/xTaskResume()

![task state transitions](http://www.freertos.org/tskstate.gif)

## FreeRTOS's Task Priorities
Priority range is [0, **configMAX_PRIORITIES**). Low priority numbers denote low priority tasks. The idle task has priority zero (**tskIDLE_PRIORITY**).

FreeRTOS picks the task of **highest priority** to run, if several tasks shares the same priority, **round robin** schema is used.

## IDLE task
The idle task is responsible for freeing memory allocated by the RTOS to tasks that have since been deleted. It is therefore **important** in applications that make use of the vTaskDelete() function to ensure the idle task is not starved of processing time.

## Co-Routine
The benefit of a co-routines lower RAM usage  
Co-routines are scheduled by repeated calls to vCoRoutineSchedule(). The best place to call vCoRoutineSchedule() is from the idle task hook  
[Cooperative multitasking](https://en.wikipedia.org/wiki/Cooperative_multitasking)

# Queue
![queue example](http://www.freertos.org/queue_animation.gif)
FreeRTOS Queue is "Messages are sent through queues by **copy**", and this implementation is naturally suited for use in a memory protected environment.  
If more than one task block on the same queue then the task with the highest priority will be the task that is unblocked first.(wake up highest priority 1st)

# Binay/Counting Semaphore (no priority inheritance)
# Mutex (priority inheritance)

# Stack Overflow Protection
* It is likely that the stack will reach its greatest (deepest) value **after the RTOS kernel has swapped the task out of the Running state** because this is when the stack will contain the task context. At this point the RTOS kernel can check that the processor stack pointer remains within the valid stack space. 
* When a task is first created its **stack is filled with a known value**. When swapping a task out of the Running state the RTOS kernel can check the last 16 bytes within the valid stack range to ensure that these known values have not been overwritten by the task or interrupt activity.

# Code Analysis (stm32f4)
## Boot
1. After reset, the MCU starts in **thread** mode, stack pointer is **msp**
2. The 1st entry of vector table is **initial stack**, the 2nd one is **reset handler**, they're loaded from flash
3. In reset handler, it firstly copy the **data** segment
4. it then zero fill the **bss** segment
5. `SystemInit` is called to initialize clock
6. `__libc_init_array` is called to init some c lib
7. enter C `main()`

## In `main()`
1. `NVIC_PriorityGroupConfig( NVIC_PriorityGroup_4 )`, in this case,  all priority bits are assigned as preemption priority bits.
2. Creat tasks, e.g.  
```C
xTaskCreate(prvTaskLed3, "LED3", configMINIMAL_STACK_SIZE, (void *) NULL, ( (tskIDLE_PRIORITY + 1) | portPRIVILEGE_BIT ), NULL );
```
3. `vTaskStartScheduler()`

## Create task
1. alloc **TCB** and **stack**
2. initialize TCB variables:
	1. test
