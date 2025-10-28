# 20251028-riscv-registers-verify

- 背景：收到用户提供的 RISC-V 整数寄存器表（x0–x31），需整理入库。
- 争议点：x1 `ra` 在调用约定中的保存类型；需与 RISC-V psABI 对齐。
- 已核验（依据：RISC-V ELF psABI / Calling Convention）：
  - 被调用者保存（Callee-Saved，非易失）：`s0/fp`、`s1`、`s2`–`s11`，`sp`（按约定需在返回时恢复）。
  - 调用者保存（Caller-Saved，易失）：`ra`、`t0`–`t6`、`a0`–`a7`。
  - 特殊：`zero`（硬连为 0，不可写）、`gp`、`tp`。
- 拟入库版本（更正后的表格）：

| 寄存器 | 别名 (ABI) | 角色 / 意义 | 保存类型 |
|---|---|---|---|
| x0 | zero | 硬线零寄存器 (Hardwired to 0) | 特殊（不可写） |
| x1 | ra | 返回地址 (Return Address) | 调用者保存 (Caller-Saved) |
| x2 | sp | 栈指针 (Stack Pointer) | 被调用者保存 (Callee-Saved) |
| x3 | gp | 全局指针 (Global Pointer) | 特殊 |
| x4 | tp | 线程指针 (Thread Pointer) | 特殊 |
| x5 | t0 | 临时寄存器 0 | 调用者保存 (Caller-Saved) |
| x6 | t1 | 临时寄存器 1 | 调用者保存 (Caller-Saved) |
| x7 | t2 | 临时寄存器 2 | 调用者保存 (Caller-Saved) |
| x8 | s0 / fp | 保存寄存器 0 / 帧指针 | 被调用者保存 (Callee-Saved) |
| x9 | s1 | 保存寄存器 1 | 被调用者保存 (Callee-Saved) |
| x10 | a0 | 函数参数 0 / 返回值 0 | 调用者保存 (Caller-Saved) |
| x11 | a1 | 函数参数 1 / 返回值 1 | 调用者保存 (Caller-Saved) |
| x12 | a2 | 函数参数 2 | 调用者保存 (Caller-Saved) |
| x13 | a3 | 函数参数 3 | 调用者保存 (Caller-Saved) |
| x14 | a4 | 函数参数 4 | 调用者保存 (Caller-Saved) |
| x15 | a5 | 函数参数 5 | 调用者保存 (Caller-Saved) |
| x16 | a6 | 函数参数 6 | 调用者保存 (Caller-Saved) |
| x17 | a7 | 函数参数 7 | 调用者保存 (Caller-Saved) |
| x18 | s2 | 保存寄存器 2 | 被调用者保存 (Callee-Saved) |
| x19 | s3 | 保存寄存器 3 | 被调用者保存 (Callee-Saved) |
| x20 | s4 | 保存寄存器 4 | 被调用者保存 (Callee-Saved) |
| x21 | s5 | 保存寄存器 5 | 被调用者保存 (Callee-Saved) |
| x22 | s6 | 保存寄存器 6 | 被调用者保存 (Callee-Saved) |
| x23 | s7 | 保存寄存器 7 | 被调用者保存 (Callee-Saved) |
| x24 | s8 | 保存寄存器 8 | 被调用者保存 (Callee-Saved) |
| x25 | s9 | 保存寄存器 9 | 被调用者保存 (Callee-Saved) |
| x26 | s10 | 保存寄存器 10 | 被调用者保存 (Callee-Saved) |
| x27 | s11 | 保存寄存器 11 | 被调用者保存 (Callee-Saved) |
| x28 | t3 | 临时寄存器 3 | 调用者保存 (Caller-Saved) |
| x29 | t4 | 临时寄存器 4 | 调用者保存 (Caller-Saved) |
| x30 | t5 | 临时寄存器 5 | 调用者保存 (Caller-Saved) |
| x31 | t6 | 临时寄存器 6 | 调用者保存 (Caller-Saved) |

- 待确认：是否按上述表格作为最终版本入库？若确认，我将创建：
  `categories/computer-organization-design/instruction-set-architecture/riscv-registers.md`。
- 参考：RISC-V ELF psABI Specification（调用约定章节）。
