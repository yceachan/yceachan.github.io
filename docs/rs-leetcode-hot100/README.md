# 专题笔记索引

本目录按主题归档在刷题与系统编程实践中沉淀的笔记，覆盖 Cargo 工程实践、Rust OJ 标准 IO、容器与所有权细节，以及后续持续扩展的 Rust 系统编程进阶与嵌入式 C / 嵌入式 Linux 专题。

## 01 · Cargo 工程管理

- [01 · Cargo 工程管理与刷题排障杂记](01-cargo工程管理/01-杂记.md)：Workspace / Package / Binary Target、多 `main` 自动发现、`struct Solution;` 与 E0116、`rustdoc` 联动、SSHFS 排障
- [02 · Cargo 源码自动发现与手动管理](01-cargo工程管理/02-Cargo源码自动发现与手动管理.md)：Target 发现 vs `rustc` 模块树两层模型、5 类目标约定、`[lib]` / `[[bin]]` / `autobins` 手动接管、`mod.rs` 与同名 `.rs` 对比、`cargo metadata` 核查
- [03 · Rust 层次化编程与可见性封装](01-cargo工程管理/03-Rust层次化编程与可见性封装.md)：五层工程架构与单向依赖、私有 `mod` + `pub use` 门面封装、5 档精细可见性（`pub(super)` / `pub(crate)`）、父不可见子私有陷阱与三阶段演进

## 02 · IO 流程

- [01 · OJ 的标准 IO 范式](02-io流程/01-OJ的标准IO范式.md)：`Read` / `BufRead` 缓冲模型与封装边界、整块分词、按行流式、跨块 `Scanner`、`BufWriter`、`StdinLock` 同线程死锁
- [02 · 从标准输入重定向到 Rust 文件读写](02-io流程/02-文件IO与重定向.md)：Shell 重定向、`File`、`BufReader` / `BufWriter`

## 03 · 容器

- [01 · 迭代器方法链与过程中的所有权细节](03-容器/01-迭代器方法链与过程中的所有权细节.md)：`iter()` / `iter_mut()` / `into_iter()`、`Option<&&i32>` 追踪、`by_ref().take(n)`、`FnMut` 借用链与 NLL
- [02 · 迭代器常用动词与闭包捕获机制](03-容器/02-迭代器常用动词与闭包捕获机制.md)：惰性适配器（`map` / `filter` / `filter_map` / `flat_map`）与急切消费者（`fold` / `reduce` / `collect`）、`|...|` 参数语义、Rust 自动捕获 / `move` / 混合捕获与 C++ Lambda 对照

## 04 · 泛型与 Trait

- [01 · 泛型与 Trait 约束实战指南](04-泛型与Trait/01-泛型与Trait约束实战指南.md)：Trait 定义与关联类型、4 种约束写法（行内 / `where` / `impl Trait` / Blanket impl）、`line2_vec` 的 `<T as FromStr>::Err` 根因拆解、静态单态化 vs `&dyn Trait` 胖指针对比

## 每日推送记录

| 日期 | 语言 | 专题 |
|---|---|---|
| 2026-12-15 | Rust | [02 · 从标准输入重定向到 Rust 文件读写](02-io流程/02-文件IO与重定向.md) |
