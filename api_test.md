# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`define `[`_TASK_PRIORITY`](#painlessMesh_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85)            | 
`define `[`_TASK_STD_FUNCTION`](#painlessMesh_8h_1a751f76729155e860a7b2c854887cefba)            | 
`define `[`NODE_TIMEOUT`](#painlessMesh_8h_1ad735cb9e6bff56e96579c66d1db87e3e)            | 
`define `[`MIN_FREE_MEMORY`](#painlessMesh_8h_1a01e2fbf82fd2443c59396fa1b2a9e67b)            | 
`define `[`MAX_MESSAGE_QUEUE`](#painlessMesh_8h_1a9f7e55219e1d98d7f1a332b13ee9d6e9)            | 
`define `[`MAX_CONSECUTIVE_SEND`](#painlessMesh_8h_1a83a27208409404286dc799f5fc97a478)            | 
`define `[`MAX_CONN`](#painlessMesh_8h_1a824f45aaf6041e2e0c6b91551e82a4b6)            | 
`define `[`_TASK_PRIORITY`](#painlessMeshConnection_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85)            | 
`define `[`_TASK_STD_FUNCTION`](#painlessMeshConnection_8h_1a751f76729155e860a7b2c854887cefba)            | 
`define `[`_TASK_PRIORITY`](#painlessMeshSTA_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85)            | 
`define `[`_TASK_STD_FUNCTION`](#painlessMeshSTA_8h_1a751f76729155e860a7b2c854887cefba)            | 
`define `[`SCAN_INTERVAL`](#painlessMeshSTA_8h_1a94ae66ba8697786c3808790a66153c65)            | 
`define `[`TIME_SYNC_INTERVAL`](#painlessMeshSync_8h_1ae96aa4fafcb44ccfb53e8694389cdce1)            | 
`define `[`NUMBER_OF_TIMESTAMPS`](#painlessMeshSync_8h_1ac52d6d8b1cdc47027c764e5dec70eeb3)            | 
`define `[`TIME_SYNC_ACCURACY`](#painlessMeshSync_8h_1a8129e854765c33437b1d6be170867375)            | 
`define `[`_TASK_PRIORITY`](#TaskScheduler_8cpp_1a83ed9e814fc7f0d310d90a1e1bb7bf85)            | 
`define `[`_TASK_STD_FUNCTION`](#TaskScheduler_8cpp_1a751f76729155e860a7b2c854887cefba)            | 
`enum `[`nodeMode`](#painlessMesh_8h_1abe5fd09e2f3bc8ba3b0ecd932e0c10b6)            | 
`enum `[`meshPackageType`](#painlessMesh_8h_1ab2c05e245cdff0346d407cbb42c23470)            | 
`enum `[`debugType_t`](#painlessMesh_8h_1aeaca9ced83ca15a800dfe44a775a99e0)            | 
`enum `[`timeSyncMessageType_t`](#painlessMeshSync_8h_1aa31605338d4d4f58dc28fc7c67c94143)            | 
`public bool ICACHE_FLASH_ATTR `[`stringContainsNumber`](#painlessMesh_8h_1a225aebb430f9c0fcb37662702adb5d62)`(const String & subConnections,const String & nodeIdStr,int from)`            | Check whether a string contains a numeric substring as a complete number
`public void `[`meshRecvCb`](#painlessMeshConnection_8cpp_1a1e763f69fa0dc7be95966d73bca8a2b5)`(void * arg,AsyncClient *,void * data,size_t len)`            | 
`public void `[`tcpSentCb`](#painlessMeshConnection_8cpp_1a4c3963c9bb0ec14455dcd6031946ca01)`(void * arg,AsyncClient * tpcb,size_t len,uint32_t time)`            | 
`public bool ICACHE_FLASH_ATTR `[`stringContainsNumber`](#painlessMeshConnection_8cpp_1aa8e34d4c1080255ad30eb174aabe4bd8)`(const String & subConnections,const String & nodeIdStr,int from)`            | Check whether a string contains a numeric substring as a complete number
`class `[`MeshConnection`](#classMeshConnection) | 
`class `[`painlessMesh`](#classpainlessMesh) | 
`class `[`ReceiveBuffer`](#classReceiveBuffer) | ReceivedBuffer handles pbuf pointers.
`class `[`SentBuffer`](#classSentBuffer) | 
`class `[`StationScan`](#classStationScan) | 
`class `[`timeSync`](#classtimeSync) | 
`struct `[`temp_buffer_t`](#structtemp__buffer__t) | 

## Members

#### `define `[`_TASK_PRIORITY`](#painlessMesh_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85) 

#### `define `[`_TASK_STD_FUNCTION`](#painlessMesh_8h_1a751f76729155e860a7b2c854887cefba) 

#### `define `[`NODE_TIMEOUT`](#painlessMesh_8h_1ad735cb9e6bff56e96579c66d1db87e3e) 

#### `define `[`MIN_FREE_MEMORY`](#painlessMesh_8h_1a01e2fbf82fd2443c59396fa1b2a9e67b) 

#### `define `[`MAX_MESSAGE_QUEUE`](#painlessMesh_8h_1a9f7e55219e1d98d7f1a332b13ee9d6e9) 

#### `define `[`MAX_CONSECUTIVE_SEND`](#painlessMesh_8h_1a83a27208409404286dc799f5fc97a478) 

#### `define `[`MAX_CONN`](#painlessMesh_8h_1a824f45aaf6041e2e0c6b91551e82a4b6) 

#### `define `[`_TASK_PRIORITY`](#painlessMeshConnection_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85) 

#### `define `[`_TASK_STD_FUNCTION`](#painlessMeshConnection_8h_1a751f76729155e860a7b2c854887cefba) 

#### `define `[`_TASK_PRIORITY`](#painlessMeshSTA_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85) 

#### `define `[`_TASK_STD_FUNCTION`](#painlessMeshSTA_8h_1a751f76729155e860a7b2c854887cefba) 

#### `define `[`SCAN_INTERVAL`](#painlessMeshSTA_8h_1a94ae66ba8697786c3808790a66153c65) 

#### `define `[`TIME_SYNC_INTERVAL`](#painlessMeshSync_8h_1ae96aa4fafcb44ccfb53e8694389cdce1) 

#### `define `[`NUMBER_OF_TIMESTAMPS`](#painlessMeshSync_8h_1ac52d6d8b1cdc47027c764e5dec70eeb3) 

#### `define `[`TIME_SYNC_ACCURACY`](#painlessMeshSync_8h_1a8129e854765c33437b1d6be170867375) 

#### `define `[`_TASK_PRIORITY`](#TaskScheduler_8cpp_1a83ed9e814fc7f0d310d90a1e1bb7bf85) 

#### `define `[`_TASK_STD_FUNCTION`](#