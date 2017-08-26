* driver: add powerhal interface to touch screen driver (ft3x27)
* config: Change thermal sensor and throttle configurations
* vmm: DVFS on CPU rail, freq upper limit to 900MHz
* driver: control touch screen though powerhal only, remove the .driver.pm callbacks. 比如因为app后台唤醒，touch就被唤醒了
---
* ble: fixing func arg width truncated, 导致ble包传输出错
* makefile: 把PROJECT_SHORT_CODE传到sensor core端makefile，使float/double支持能正常编译进去
* fw: correct gpio_expander 的io极性
* linker: console_backends_end对齐
* battery: 没插battery导致反复报没电、充电(charger state change)而卡死系统
* adc: adc sharing by lock
* charger: mr reset to 10s
* debug: print sleep blocker
* led: check return value of led_get_status
* cpu_freq: add 100Mhz tcmd
* deepsleep: counter_alarm accepts count number at 32KHz clk domain, not ms.
* soc dcdc: pwm适用大电流，pfm适用小电流
* bootloader: add shutdown in bootloader
* cos
* i2c: speed to fast mode(400kHz)
* spi: 如果一个async传输出错，则后续的req都被cache
* wake source logger:如果是gpio，那么是哪个gpio，如果是aon timer，那么因为哪个semaphore超时导致的唤醒
* leak: service connection object leak, always open, but never close
* fota: forground fota
* spi/i2c: memory corruption
	1. declear *semaphore* on stack, if semaphore timeout, and other callback call sema_give, it can change the **old** memory pos of semaphore
	2. xfer buffer is freed if semaphore timeout, if xfer timeout, it's freed immediatly, but the callback can touch this memory later in irq callback
* properties: 没有写到persistent flash
* usb: fix race condition when ep queue but usb disconnected
* device capability query
* usb mass storage: scsi Command Block Wrapper - Command Status Wrapper
