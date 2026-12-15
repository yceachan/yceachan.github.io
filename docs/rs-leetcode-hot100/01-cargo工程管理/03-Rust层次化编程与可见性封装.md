---
title: Rust 层次化编程与可见性封装
tags: [Rust, Cargo, Module, Visibility, Architecture, Facade]
note_types: Cognition
created: 2026-12-15
updated: 2026-12-15

---

# Rust 层次化编程与可见性封装

在嵌入式 C 工程里，分层架构往往依赖人工纪律（公共 `.h`、内部 `*_internal.h`、`static` 静态函数与目录约定），一旦某处多写了一句 `#include`，跨层依赖就会悄无声息地蔓延。Rust 则把分层封装直接做进了编译器：**用 `mod` 构筑唯一的模块树，用 `pub` / `pub(crate)` / `pub(super)` 筑起编译期不可逾越的访问边界，再用“私有 `mod` + `pub use` 重导出”彻底解耦“磁盘文件怎么拆”和“外部 API 怎么调”**。本文结合本仓库刚跑通的 `lib.rs -> utils.rs -> utils/line2_vec.rs <- bin/p0136/main.rs` 重构实战，梳理 Rust 层次化编程的核心范式。

## 一、Rust 工程的五层结构与依赖方向

从宏观仓库到单个函数，Rust 的代码组织按 5 个层级严格嵌套，每一层都有清晰的边界职责：

| 层级 | 对应载体 | 核心职责 | 嵌入式 C / CMake 类比 |
|---|---|---|---|
| **1. Workspace** | 顶层 `[workspace]` | 协调多个关联 Package，共享 `Cargo.lock` 与构建目录 | 顶层多工程 CMake 聚合根 |
| **2. Package** | `Cargo.toml` | 依赖管理与分发单元（如 `leetcode-hot100`） | 单个独立子项目 / 组件包 |
| **3. Crate** | `src/lib.rs`、`src/bin/*/main.rs` | 独立编译单元与最高隔离边界（**`bin` 依赖 `lib`，反向绝对禁止**） | 静态库 `.a` 与可执行 ELF |
| **4. Module** | `pub mod utils;` / `mod line2_vec;` | 单 Crate 内部的命名空间与封装墙 | 逻辑模块 / 子系统目录 |
| **5. Item** | `fn`、`struct`、`trait`、`const` | 具体逻辑与数据实现 | 函数、结构体与常量 |

以本仓库当前的分层为例，四层各司其职、依赖严格单向流动：

```text
应用 / 驱动层   src/bin/p0136-只出现一次的数字/main.rs   ──┐  仅在 main() 调库；impl Solution 零依赖
                                                          ▼
库根门面层      src/lib.rs                                pub mod utils;
                                                          ▼
子领域门面层    src/utils.rs                              mod line2_vec; + pub use line2_vec::line2_vec;
                                                          ▼
内部实现层      src/utils/line2_vec.rs                    pub fn line2_vec<T>() -> Vec<T> { ... }
```

- **单向依赖红线**：`src/bin/*` 可以调用 `src/lib.rs` 暴露的工具，但 `src/lib.rs` 绝不感知任何具体题目；每道题的 `impl Solution` 保持纯标准库自包含，保证直接复制到力扣零修改通过。

## 二、核心机制一：`mod` 与 `pub use` 分离“文件布局”与“对外接口”

C 的 `#include` 把“加载代码”和“引入符号”绑在了一起；Rust 将其彻底拆成两个正交动作：

- **`mod`（挂载归属权）**：决定某个 `.rs` 文件挂在模块树的哪个节点下，**每个模块文件全 Crate 只能被 `mod` 声明一次**。
- **`pub use`（Facade 门面重导出）**：不加载任何文件，只把深层实现的公开函数“抬升”到上层门面暴露出去。

```rust
// --- src/utils.rs（子领域门面）---
mod line2_vec;                 // 1. 私有挂载实现文件：外部看不到 utils::line2_vec 这个模块
pub use line2_vec::line2_vec;  // 2. 重导出函数：外部直接调用 utils::line2_vec()

// --- src/bin/p0136-只出现一次的数字/main.rs（调用方）---
use leetcode_hot100::utils;

fn main() {
    let nums: Vec<i32> = utils::line2_vec();
}
```

这套 **“私有子模块 + `pub use` 门面”** 带来的工程红利非常直接：
1. **重构零破坏**：以后你把 `utils/line2_vec.rs` 改名成 `utils/io.rs`，或者把 1 个大文件拆成 `input.rs`、`parser.rs` 两个文件，只要 `src/utils.rs` 里继续保持 `pub use ...::line2_vec;`，**100 道题的 `main.rs` 一行代码都不用改**。
2. **命名空间不冲突**：Rust 把**模块/类型命名空间**与**函数/值命名空间**分开管理，因此 `mod line2_vec;` 和 `pub use line2_vec::line2_vec;`（甚至改名 `pub use line2_vec::line2vec as line2_vec;`）可以共存且零告警。

## 三、核心机制二：5 档精细可见性与单向可见规则

Rust 默认**一切皆私有（Private by Default）**，并提供 5 档精确到模块树节点的可见性控制，完整取代 C 里的 `static` 与“私有头文件”约定：

| 可见性修饰 | 可访问范围 | 嵌入式 C 类比 | 典型用途 |
|---|---|---|---|
| **默认私有**（不写 `pub`） | 仅当前模块及其**所有子模块** | `.c` 文件内的 `static` 函数 | 内部辅助逻辑、供同模块 `#[cfg(test)] mod tests` 测私有函数 |
| `pub(self)` | 等价于默认私有 | 同上 | 显式强调私有 |
| `pub(super)` | 仅对**直接父模块**可见 | 仅向上一层驱动层开放的内部接口 | 子文件把辅助工具交给父门面汇总，不外泄给兄弟/外部 |
| `pub(in crate::utils)` | 仅对指定祖先模块子树内可见 | 某子系统目录专用的内部头文件 | `utils` 内部多文件互相调用，但绝不漏出 `utils` 边界 |
| `pub(crate)` | **整个当前 Crate 内共享**，对外部 Crate 不可见 | 库内部 `internal.h` | `lib.rs` 内跨模块复用，但不对 `src/bin/*` 暴露 |
| `pub` | 彻底对外公开（跨 Crate 可见） | 公共 API 头文件 `public.h` | 稳定对外契约（仍需父级路径公开或经 `pub use` 透出） |

### 容易反直觉的一条核心规则：**子可见父私有，父不可见子私有**

- **子模块 → 父模块**：子模块天生能访问父模块的私有项（例如 `tests` 子模块能直接调用父模块里的私有函数做白盒单测）。
- **父模块 → 子模块**：父模块**无权**窥探子模块的私有项！子模块内部没标 `pub`（或 `pub(super)`）的东西，连它的亲爹模块都拿不到。

### 模块树路径导航（类比文件系统）

| 前缀 | 含义 | 类比路径 |
|---|---|---|
| `crate::` | 从**当前 Crate 根**（`lib.rs` 或当前 `main.rs`）出发的绝对路径 | `/` |
| `super::` | 从**上一级父模块**出发的相对路径 | `../` |
| `self::` | 从**当前模块**出发的相对路径 | `./` |

## 四、陷阱：下层已做门面封装，上层却硬钻私有子模块

### 1. 还原真实踩坑链路

重构 `line2_vec` 时，我们在 `src/utils.rs` 里把实现文件设为私有并做了重导出：

```rust
// src/utils.rs
mod line2_vec;
pub use line2_vec::line2_vec;
```

但在 `src/lib.rs` 里沿用了旧的三层写法：

```rust
// src/lib.rs
pub mod utils;
pub use utils::line2_vec::line2_vec; // ❌ 报错：module `line2_vec` is private
```

编译器立即拒绝，并在提示中精准指出：`consider importing this function through its public re-export instead: utils::line2_vec`。

### 2. 定性

这是**跨层穿透陷阱**——下层已经收口成门面 API，上层却试图绕过门面直接伸手抓内部实现文件。

### 3. 机制根因（Why）

1. **父不能看子私有**：`utils` 是 `lib.rs` 的子模块，`line2_vec` 是 `utils` 内部的私有子模块，因此 `lib.rs` 无权穿过 `utils::line2_vec::...` 这一层私有模块路径。
2. **重导出已接管公开路径**：`utils.rs` 的 `pub use line2_vec::line2_vec;` 已经把函数提升到 `utils::line2_vec`，外部与上层统一只应认这个公开出口。

### 4. 源头解法与修正对比（How）

每一层只对接紧邻下层暴露出来的公开契约，不越级依赖实现文件结构：

```rust
// ✅ src/lib.rs（只暴露 utils 模块，调用方写 utils::line2_vec()）
pub mod utils;

// ✅ 如果还想在库顶层再提供一个扁平入口（调用方也可直接写 leetcode_hot100::line2_vec()）
//    同样走下层公开的门面路径，绝不穿透私有子模块：
// pub use utils::line2_vec;
```

## 五、从刷题小仓到系统工程的三阶段演进

按需渐进分层，既不过度设计，又保留向上演进的平滑路径：

| 演进阶段 | 适用规模 | 推荐层次结构 | 关键手段 |
|---|---|---|---|
| **阶段 1：单文件 / 浅门面**（本仓库当前） | 工具函数 1–5 个 | `lib.rs` → `utils.rs` → 私有实现文件 | 私有 `mod` + `pub use`；`bin` 仅在 `main()` 调用 `lib` |
| **阶段 2：按领域分模块 + `prelude`** | 工具增多（IO、链表、二叉树、图论建图） | `lib.rs` 下拆 `io`、`list`、`tree` 等模块，内部用 `pub(crate)` 共享解析器 | 新增 `pub mod prelude;`，统一 `pub use` 最常用的 3–5 个函数，调用方一行 `use leetcode_hot100::prelude::*;` |
| **阶段 3：多 Crate Workspace** | 大型系统 / OSCamp 内核 / 嵌入式固件 | 拆成 `hal`（硬件抽象）、`core-algo`（`no_std` 核心库）、`firmware`（入口）多个 Package | 利用 **Crate 边界**在编译期彻底杜绝循环依赖与跨层耦合 |

### 3 分钟微练习

1. 在 `src/utils/line2_vec.rs` 中新增一个内部辅助函数 `fn trim_non_empty(s: &str) -> &str`（不写 `pub`），分别尝试在 `src/utils.rs` 和 `src/lib.rs` 中调用它，亲眼确认“父不可见子私有”。
2. 把它依次改成 `pub(super)` 与 `pub(crate)`，观察它在 `utils.rs`、`lib.rs` 以及 `src/bin/p0136-.../main.rs` 三处的可见性变化，彻底内化 Crate 边界与模块边界的区别。

> [!note]
> **Ref:** [The Rust Reference: Visibility and Privacy](https://doc.rust-lang.org/reference/visibility-and-privacy.html) | [The Rust Book: Separating Modules into Different Files](https://doc.rust-lang.org/book/ch07-05-separating-modules-into-different-files.html) | [关联笔记 · Cargo 源码自动发现与手动管理](02-Cargo源码自动发现与手动管理.md) | [关联笔记 · Cargo 工程管理与刷题排障杂记](01-杂记.md)
