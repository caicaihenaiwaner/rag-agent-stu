# [内部笔记] 关于 A100 NPU 深度重启隐藏参数的发现

**日期：** 2024-05-10
**作者：** 实验室调试组

在针对 A100 系列机器人进行 `Neural_Buffer_Overload` (红灯闪烁三次) 的压力测试中，我们发现官方手册（Document 2）描述的重启过程是不完整的。

### 核心发现
通过反汇编系统内核镜像，我们发现 `sys_restart --level deep` 指令支持一个未公开的隐藏参数：
`--keep-cache`

### 预期行为
该参数理论上允许在执行 NPU 深度重启时保留 `Volatile Sensor Cache`（瞬时传感器缓存）。这对于分析缓冲区溢出前的原始点云数据至关重要。

### 遗留问题
我们在多台设备上尝试执行 `sys_restart --level deep --keep-cache`，却频繁遭遇 `Error: Buffer_Lock_Failed`。目前尚不清楚该命令的底层依赖逻辑，需查阅《系统守护进程同步协议》以确认内存锁定权限。