---
title: RISC-V 整数寄存器与调用约定
category: computer-organization-design
subcategory: instruction-set-architecture
tags: [riscv, abi, calling-convention]
keywords: [registers, caller-saved, callee-saved, ra, sp]
created: 2025-10-28
updated: 2025-10-28
source: 用户提供表 + RISC-V psABI 核验
author: 用户
summary: RISC-V x0–x31 别名、角色与保存约定（已按 psABI 核验）
---

# RISC-V 整数寄存器与调用约定

| 寄存器 | 别名 (ABI) | 角色 / 意义 | 保存类型 |
|---|---|---|---|
| x0 | zero | 硬线零寄存器 (Hardwired to 0) | 特殊（不可写） |
| x1 | ra | 返回地址 (Return Address) | 调用者保存 (Caller-Saved) |
| x2 | sp | 栈指针 (Stack Pointer) | 被调用者保存 (Callee-Saved) |
| x3 | gp | 全局指针 (Global Pointer) | 特殊 |
| x4 | tp | 线程指针 (Thread Pointer) | 特殊 |
| x5 | t0 | 临时寄存器 0 | 调用者保存 |
| x6 | t1 | 临时寄存器 1 | 调用者保存 |
| x7 | t2 | 临时寄存器 2 | 调用者保存 |
| x8 | s0 / fp | 保存寄存器 0 / 帧指针 (Frame Pointer) | 被调用者保存 |
| x9 | s1 | 保存寄存器 1 | 被调用者保存 |
| x10 | a0 | 参数 / 返回值 0 | 调用者保存 |
| x11 | a1 | 参数 / 返回值 1 | 调用者保存 |
| x12 | a2 | 参数 2 | 调用者保存 |
| x13 | a3 | 参数 3 | 调用者保存 |
| x14 | a4 | 参数 4 | 调用者保存 |
| x15 | a5 | 参数 5 | 调用者保存 |
| x16 | a6 | 参数 6 | 调用者保存 |
| x17 | a7 | 参数 7 | 调用者保存 |
| x18 | s2 | 保存寄存器 2 | 被调用者保存 |
| x19 | s3 | 保存寄存器 3 | 被调用者保存 |
| x20 | s4 | 保存寄存器 4 | 被调用者保存 |
| x21 | s5 | 保存寄存器 5 | 被调用者保存 |
| x22 | s6 | 保存寄存器 6 | 被调用者保存 |
| x23 | s7 | 保存寄存器 7 | 被调用者保存 |
| x24 | s8 | 保存寄存器 8 | 被调用者保存 |
| x25 | s9 | 保存寄存器 9 | 被调用者保存 |
| x26 | s10 | 保存寄存器 10 | 被调用者保存 |
| x27 | s11 | 保存寄存器 11 | 被调用者保存 |
| x28 | t3 | 临时寄存器 3 | 调用者保存 |
| x29 | t4 | 临时寄存器 4 | 调用者保存 |
| x30 | t5 | 临时寄存器 5 | 调用者保存 |
| x31 | t6 | 临时寄存器 6 | 调用者保存 |

- 注：被调用者保存寄存器在函数返回前需恢复原值；调用者保存寄存器在调用前自行备份。
- 特殊寄存器：`zero` 不可写；`gp`、`tp` 在 ABI 中有特定用途。

## 参考
- RISC-V ELF psABI Specification（Calling Convention）
