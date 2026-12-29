# Robot API

[Examples](examples/)<br>
[Robokit API Protocol](https://seer-group.feishu.cn/wiki/EvOMwPyJZiQIbmkLvCTct64Qnrb)<br>
[TCP/IP API lookup table](https://seer-group.feishu.cn/wiki/ACmiwbkpBilQ0bkmOR2cJ2Lenvf?table=tblgIAVUDKczYF9y&view=vewwYZkWvm)<br>

## How to use the examples

1. Open the protocol guide in Feishu and expand **API** in the sidebar. Choose **TCP/IP API** for request and response messages or **ModbusTcp API** for register access.
2. For TCP/IP, use the lookup table to find the operation, then check its port, message number and payload in the guide. For Modbus TCP, check the register type, address offset and units.
3. Choose a matching sample in [examples/](examples/). Follow its setup instructions and configure the test robot address locally. Keep credentials and site settings out of Git.
4. Start with a read-only query such as **Query Robot Information**. Compare the response with the guide for your software version before testing any commands that change robot state.

Use Feishu for current protocol details. This directory contains example code and usage notes only.
