## CRC implementation
There are three main types of CRC implementation:

1. Pure software
2. By software with hardware support
3. Pure hardware

This library support all of them. By default, a pure software implementation is available on the mcb\_usr.c file. The method is declared as weak, so the users may overwrite the function by its own implementation using hardware support from the device. Furthermore, if the device is able to compute automatically the CRC, during the initialization of the instance the parameter bCalcCrc is used to disable the software CRC. 