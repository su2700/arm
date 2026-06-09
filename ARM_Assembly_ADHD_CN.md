# 🚀 ARM 汇编基础：从零到英雄 (ADHD 友好版)

![ARM 汇编系列教程](https://azeria-labs.com/wp-content/uploads/2017/03/arm_assembly_basics_tutorial_series-1024x337.png)

> **导读：** 觉得看长篇大论头疼？没关系，这里只有干货！这是你进入 ARM 漏洞利用开发（Exploit Development）的第一步。

---

## 💡 为什么我要学 ARM？ (TL;DR)
*   **无处不在：** 你的手机、路由器、智能家居（IoT）全是 ARM。
*   **安全前沿：** 现在针对 IoT 的攻击（如缓冲区溢出）越来越多。
*   **简单入门：** ARM 比 Intel 的汇编更简洁、更符合逻辑。

---

## 🆚 ARM vs. Intel (快餐版对比)

| 特性 | Intel (x86) | ARM |
| :--- | :--- | :--- |
| **全称** | **CISC** (复杂指令集) | **RISC** (精简指令集) |
| **逻辑** | 像“全能大厨”，一个指令能干很多杂事 | 像“快餐店员工”，动作单一但极快 |
| **内存访问** | 很多指令都能直接折腾内存 | **只有** Load/Store 指令能碰内存 |
| **寄存器** | 较少 | 很多（你的临时工作台） |

![ARM vs Intel Load/Store 模型对比](https://azeria-labs.com/wp-content/uploads/2017/03/arm_vs_intel_load_store-1024x576.png)

> **关键点：** 在 ARM 里，想改个内存里的数字？你得：
> 1.  **Load:** 把数字从内存拿到寄存器。
> 2.  **Op:** 在寄存器里加减乘除。
> 3.  **Store:** 把结果存回内存。

---

## 🛠️ 准备工具
*   **设备：** 树莓派 (Raspberry Pi) 或 **QEMU 虚拟机**。
*   **系统：** 建议用 32 位 ARM 环境 (ARMv6)。
*   **调试器：** GDB (必不可少)。

![ARM 版本与架构对应表](https://azeria-labs.com/wp-content/uploads/2017/03/arm_version_naming-1024x576.png)

---

## 🧬 汇编的“内幕” (Under the Hood)
1.  **本质：** 电脑只懂“电压高低” (1 和 0)。
2.  **机器码：** `1110 0001 1010...` (这谁记得住啊！🤯)
3.  **汇编助记符：** 给这些 01 起了好记的名字。
    *   例如：`MOV R2, R1` = 把 R1 的内容搬到 R2。

![从二进制到汇编助记符](https://azeria-labs.com/wp-content/uploads/2017/03/assembly_under_the_hood-1024x576.png)

4.  **流程：** 
    *   你写 `.s` 源代码 ➡️ `as` (汇编器) ➡️ `ld` (链接器) ➡️ **可执行程序**。

![汇编与链接过程](https://azeria-labs.com/wp-content/uploads/2017/03/assembling_linking-1024x576.png)

---

## 🌟 ARM 的骚操作 (必知必会)
*   **条件执行：** 几乎所有指令都可以带条件运行（例如：只有在之前的结果不相等时才执行）。
*   **双端序 (Bi-endian)：** 以前 ARM 是小端序，现在可以灵活切换，非常骚气。

---

## 🗺️ 学习路线图 (接下来干啥？)
1.  **Part 1:** 基础介绍 (就是本篇) ✅
2.  **Part 2:** 数据类型与寄存器 (你的工具箱) 🔜
3.  **Part 3:** ARM 指令集 (你的大招表)
4.  **Part 4-5:** 内存与 Load/Store
5.  **Part 6-7:** 分支、栈与函数

---

## 🔗 进阶资源
*   [Azeria Labs 官网](https://azeria-labs.com)
*   [ARM 参考手册](http://infocenter.arm.com)

---
**⚡ 别想了，动手写一行代码比看十遍书都管用！**
