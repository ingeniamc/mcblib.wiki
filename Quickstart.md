MCBLib is a C based library, that provides a communication application between a master and multiple IngeniaMC Drives.
It is based in [Ingenia MCB protocol](http://doc.ingeniamc.com/pages/viewpage.action?pageId=70682569).
This Quickstart will walk you through first contact with the library, and how to install and configure.

## Creating a new application the easy way
Clone the library into your project, and implement the functions defined in the header file `mcb_usr.h`, with the architecture dependent code, for example:

```
void Mcb_IntfSPITransfer(uint16_t u16Id, uint16_t* pu16In, uint16_t* pu16Out, uint16_t u16Sz)
{
    SPI_Transaction tSPItrans;
    tSPItrans.count = u16Sz;
    tSPItrans.rxBuf = pu16Out;
    tSPItrans.txBuf = pu16In;

    SPI_transfer(tMcbSpiHandle, &tSPItrans);
}
```

And a simple API:

```
/** Initialization of the MCB */
Mcb_TInst tMcbInst;
Mcb_Init(&tMcbInst, MCB_BLOCKING, MCB_INTF_ID, TRUE, MCB_TIMEOUT);
Mcb_TMsg tMsg;
tMsg.u16Node = u16MyNode;
tMsg.u16Addr = u16MyAddr;
tMsg.u16Cmd = MCB_REQ_READ;
Mcb_EStatus eMcbRet = Mcb_Write(&tMcbInst, &tMsg);
```
Complete example can be found in [bridge project](https://github.com/ingeniamc/serial-bridge).
