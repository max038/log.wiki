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
