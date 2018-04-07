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
`enum `[`nodeMode`](#painlessMesh_8h_1abe5fd09e2f3bc8ba3b0ecd932e0c10b6)            | 
`enum `[`meshPackageType`](#painlessMesh_8h_1ab2c05e245cdff0346d407cbb42c23470)            | 
`enum `[`debugType_t`](#painlessMesh_8h_1aeaca9ced83ca15a800dfe44a775a99e0)            | 
`public bool ICACHE_FLASH_ATTR `[`stringContainsNumber`](#painlessMesh_8h_1a225aebb430f9c0fcb37662702adb5d62)`(const String & subConnections,const String & nodeIdStr,int from)`            | Check whether a string contains a numeric substring as a complete number
`class `[`painlessMesh`](#classpainlessMesh) | 

## Members

#### `define `[`_TASK_PRIORITY`](#painlessMesh_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85) {#painlessMesh_8h_1a83ed9e814fc7f0d310d90a1e1bb7bf85}

#### `define `[`_TASK_STD_FUNCTION`](#painlessMesh_8h_1a751f76729155e860a7b2c854887cefba) {#painlessMesh_8h_1a751f76729155e860a7b2c854887cefba}

#### `define `[`NODE_TIMEOUT`](#painlessMesh_8h_1ad735cb9e6bff56e96579c66d1db87e3e) {#painlessMesh_8h_1ad735cb9e6bff56e96579c66d1db87e3e}

#### `define `[`MIN_FREE_MEMORY`](#painlessMesh_8h_1a01e2fbf82fd2443c59396fa1b2a9e67b) {#painlessMesh_8h_1a01e2fbf82fd2443c59396fa1b2a9e67b}

#### `define `[`MAX_MESSAGE_QUEUE`](#painlessMesh_8h_1a9f7e55219e1d98d7f1a332b13ee9d6e9) {#painlessMesh_8h_1a9f7e55219e1d98d7f1a332b13ee9d6e9}

#### `define `[`MAX_CONSECUTIVE_SEND`](#painlessMesh_8h_1a83a27208409404286dc799f5fc97a478) {#painlessMesh_8h_1a83a27208409404286dc799f5fc97a478}

#### `define `[`MAX_CONN`](#painlessMesh_8h_1a824f45aaf6041e2e0c6b91551e82a4b6) {#painlessMesh_8h_1a824f45aaf6041e2e0c6b91551e82a4b6}

#### `enum `[`nodeMode`](#painlessMesh_8h_1abe5fd09e2f3bc8ba3b0ecd932e0c10b6) {#painlessMesh_8h_1abe5fd09e2f3bc8ba3b0ecd932e0c10b6}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
AP_ONLY            | 
STA_ONLY            | 
STA_AP            | 

#### `enum `[`meshPackageType`](#painlessMesh_8h_1ab2c05e245cdff0346d407cbb42c23470) {#painlessMesh_8h_1ab2c05e245cdff0346d407cbb42c23470}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
TIME_DELAY            | 
TIME_SYNC            | 
NODE_SYNC_REQUEST            | 
NODE_SYNC_REPLY            | 
CONTROL            | 
BROADCAST            | 
SINGLE            | 

#### `enum `[`debugType_t`](#painlessMesh_8h_1aeaca9ced83ca15a800dfe44a775a99e0) {#painlessMesh_8h_1aeaca9ced83ca15a800dfe44a775a99e0}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
ERROR            | 
STARTUP            | 
MESH_STATUS            | 
CONNECTION            | 
SYNC            | 
S_TIME            | 
COMMUNICATION            | 
GENERAL            | 
MSG_TYPES            | 
REMOTE            | 
APPLICATION            | 
DEBUG            | 

#### `public bool ICACHE_FLASH_ATTR `[`stringContainsNumber`](#painlessMesh_8h_1a225aebb430f9c0fcb37662702adb5d62)`(const String & subConnections,const String & nodeIdStr,int from)` {#painlessMesh_8h_1a225aebb430f9c0fcb37662702adb5d62}

Check whether a string contains a numeric substring as a complete number

"a:800" does contain "800", but does not contain "80"

# class `painlessMesh` {#classpainlessMesh}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public StationScan `[`stationScan`](#classpainlessMesh_1acc067201edb7e7e5690f5deb451dc512) | 
`public size_t `[`stability`](#classpainlessMesh_1a3d53e5f91d13e3819119a5169b69ab15) | 
`public Scheduler & `[`scheduler`](#classpainlessMesh_1ac10b64c23e1047588a93402100659e27) | 
`public inline uint32_t `[`getNodeId`](#classpainlessMesh_1a47a732ba2e7df0f5bdf9a0d9697a609b)`(void)` | 
`public void `[`setDebugMsgTypes`](#classpainlessMesh_1a9d69db4e47cbc772fb16e1cadd72bc1a)`(uint16_t types)` | 
`public void `[`debugMsg`](#classpainlessMesh_1a1b40c90fbd70b9437a68c69b0e7c0777)`(debugType_t 