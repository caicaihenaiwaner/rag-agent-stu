# [系统规范] Data_Sync 守护进程操作与内存锁定协议

**文档编号：** PROTO-SYNC-99
**适用范围：** 所有运行 CoreBot OS 的 A 系列机型

### 1. 进程定义
`data_sync` 是系统底层的核心守护进程，负责管理 DMA（直接内存访问）通道与 NPU 缓存区之间的同步。

### 2. 内存锁定功能
在执行任何涉及“缓存持久化”或“内存镜像锁定”的高级硬件指令前，系统内核会强制检查 `data_sync` 的运行状态。若该进程未活跃，内核将拒绝所有 `Buffer_Lock` 相关的系统调用，并抛出错误代码：`Error: Buffer_Lock_Failed`。

### 3. 操作指令
- **状态检查：** `systemctl status data_sync`
- **启动进程：** `systemctl start data_sync`
- **自启动配置：** `systemctl enable data_sync`

**注意：** 该进程在标准待机模式下默认关闭以节省功耗。