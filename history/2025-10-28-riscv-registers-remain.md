# 2025-10-28 RISC-V 寄存器表核验（remain）

- 时间：2025-10-28
- 变更项：新增 `remain/20251028-riscv-registers-verify.md` 用于核验并征求确认。
- 原因：用户提供的表格中 x1 `ra` 保存类型与 RISC-V psABI 可能不一致，需要核验与确认。
- 依据：RISC-V ELF psABI / Calling Convention（被调用者保存：`s0`–`s11`、`sp`；调用者保存：`ra`、`t0`–`t6`、`a0`–`a7`）。
- 参考资料：RISC-V ELF psABI Specification（调用约定章节）。
- 影响/风险：若错误入库会误导后续内容；待确认后再入库到课程目录。
- 后续计划：得到确认后，在 `categories/computer-organization-design/instruction-set-architecture/` 下创建 `riscv-registers.md` 并更新 `index/` 与 `history/`。
