This page describes all the functions that must be defined or called by the user in its files.

---

#### Mcb_IntfIRQEvent

**Declaration:** mcb_usr.h

**Definition:** mcb_intf.c

**Should be overwritten by the user?**: No

IRQ signal indicates if the slave is ready to receive/transmit a new SPI message. This function manages the IRQ signal detection event. 

It **must** be called in the user files and it is highly recommended to add it inside an external interrupt ISR attached to the GPIO where IRQ is connected.  

---
 
#### Mcb_IntfReadIRQ

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Yes

IRQ signal indicates if the slave is ready to receive/transmit a new SPI message. "High" value means that the slave is ready for communication. This function is used during the initialization sequence to check if the slave is alive.

It **must** be overwritten in the user files and should return the value of the GPIO connected to the IRQ signal. The GPIO must be configured as an input.  

---

#### Mcb_IntfIsReady 

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Yes

This function checks if the SPI peripheral used for communication is ready for initiating a new transfer.

It **must** be overwritten in the users' files. Usually, MCU peripherals or SPI libraries include a register/function to check the module status.

---

#### Mcb_IntfComputeCrc

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Optional

This function is used to compute the CRC field of the MCB frame.

By default, the library includes a pure software implementation that can be replaced by the user solution if the MCU/MPU includes hardware accelerators. This function is not called if the argument *bCalcCrc* of the **Mcb_Init**  function is set to false. It should be disabled if the hardware is able to fully compute CRC during the transmission of the frame (this capability is available on STM32 MCU families for example). See this [page](https://github.com/ingeniamc/mcblib/wiki/CRC) for further information.

---

#### Mcb_IntfCheckCrc

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Optional

This function calls Mcb_IntfComputeCrc to compare the expected CRC vs the received one.

It should be modified if the argument *bCalcCrc* of the **Mcb_Init**  function is set to false so it means the hardware has full capabilities of computing CRC during frame transmission. In this case, add the hardware register / specific implementation which indicates the result of the CRC.

---

#### Mcb_GetMillis

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Recommended

This function is used to return the milliseconds passed since the program began running.

It is used for the management of the timeouts. If it is not implemented and there is an issue with the communication the code will be stuck.

---

#### Mcb_IntfSPITransfer

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Yes

Motion control bus is based on an SPI peripheral. The required configuration is:

| Parameter          | Value   |
|--------------------|---------|
| Data size          | 16 bits |
| First bit          | MSB     |
| Clock polarity     | High    |
| Clock edge         | First   |
| Maximum clock rate | 50 Mbps |

This function **must** be implemented in user files.

MCB protocol has been designed to decrease the utilization of the CPU as much as possible. For that reason the frame sizes are fixed so the user is able to use DMA and other peripheral that frees the utilization of CPU for managing the frames.

---

#### Mcb_CyclicFrameProcess

**Declaration:** mcb_usr.h

**Definition:** mcb_intf.c

**Should be overwritten by the user?**: No

This function process the received cyclic buffer.

It **must** be called in the user files and it is highly recommended to add it inside the transfer complete event from the communication interface used.  

---

#### Mcb_IntfSyncSignal

Deprecated

---

#### Mcb_IntfInitResource

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Yes

Version 0.4.8 or higher.

The library is designed to be used in both RTOS and Bare-metal solutions. Furthermore, it supports multi-slave architectures. So when the complexity of the code increases the concurrency issue between task/process increases too.

By default, the library includes a very simple "mutex" implementation that will work in simple scenarios. However, it must be replaced by user code when the application complexity increases. For example, if RTOS is used this functions must be overwritten using an RTOS mutex or semaphore.

This function initializes the "mutex" element.

---

#### Mcb_IntfDeinitResource

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Yes

The library is designed to be used in both RTOS and Bare-metal solutions. Furthermore, it supports multi-slave architectures. So when the complexity of the code increases the concurrency issue between task/process increases too.

By default, the library includes a very simple "mutex" implementation that will work in simple scenarios. However, it must be replaced by user code when the application complexity increases. For example, if RTOS is used this functions must be overwritten using an RTOS mutex or semaphore.

This function deinitializes the "mutex" element.

---

#### Mcb_IntfTryTakeResource

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Yes

The library is designed to be used in both RTOS and Bare-metal solutions. Furthermore, it supports multi-slave architectures. So when the complexity of the code increases the concurrency issue between task/process increases too.

By default, the library includes a very simple "mutex" implementation that will work in simple scenarios. However, it must be replaced by user code when the application complexity increases. For example, if RTOS is used this functions must be overwritten using an RTOS mutex or semaphore.

This function attempt to lock the "mutex". Returns if the resource is locked or not. This function is not blocking.

---

#### Mcb_IntfTakeResource

deprecated


---


#### Mcb_IntfReleaseResource

**Declaration:** mcb_usr.h

**Definition:** mcb_usr.c

**Should be overwritten by the user?**: Yes

The library is designed to be used in both RTOS and Bare-metal solutions. Furthermore, it supports multi-slave architectures. So when the complexity of the code increases the concurrency issue between task/process increases too.

By default, the library includes a very simple "mutex" implementation that will work in simple scenarios. However, it must be replaced by user code when the application complexity increases. For example, if RTOS is used this functions must be overwritten using an RTOS mutex or semaphore.

This function attempt to unlocks the "mutex".
