---
title: Cargo 源码自动发现与手动管理
tags: [Rust, Cargo, Cargo.toml, Module, Target, 工程管理]
note_types: document
created: 2026-12-15
updated: 2026-12-15

---

# Cargo 源码自动发现与手动管理

对熟悉 CMake / Makefile 的 C/嵌入式开发者来说，Cargo 源码组织中最容易混淆的地方，在于把**“文件放进目录就会自动编译”**当成一条普适规律。实际上，Rust 工程的源码发现严格分为**两层不同机制**：外层由 **Cargo** 按目录约定（或 `Cargo.toml` 手动声明）发现 **Target（Crate 根入口）**；内层由 **`rustc`** 从每个 Crate 根入口出发，**仅按源码中显式写出的 `mod xxx;` 语句**挂载其余 `.rs` 文件。厘清这两层边界，就能一次打通 `src/lib.rs`、`src/bin/`、`mod.rs`、`Cargo.toml` 手动配置与跨 Crate 引用。

## 一、两层模型：Cargo Target 发现 vs `rustc` 模块树

理解 Rust 项目编译单元划分，先分清外层（Cargo）与内层（`rustc`）各自的职责：

| 维度 | 外层：Cargo Target 发现 | 内层：`rustc` 模块树（Module Tree） |
|---|---|---|
| **管理对象** | Package 下编译出几个独立 **Crate**（1 个 `lib`、N 个 `bin`/`test`/`example`/`bench`） | 单个 Crate 内部包含哪些 `.rs` 子模块文件 |
| **发现方式** | **约定自动发现**，或用 `Cargo.toml` 的 `[lib]` / `[[bin]]` 手动指定 | **永不自动发现**，必须从 Crate 根文件显式写 `mod xxx;` 逐层挂接 |
| **入口文件** | `src/lib.rs`、`src/main.rs`、`src/bin/<name>/main.rs` 等 | 由 `mod` 语句指向的 `foo.rs` 或 `foo/mod.rs` |
| **可见性边界** | 不同 Target 是**不同 Crate**，跨 Target 只能访问 `pub` 项 | 同 Crate 内共享模块树，支持 `pub(crate)`、`super::`、`crate::` |
| **C / CMake 类比** | `add_library` / `add_executable`（声明编译产物） | 单个目标里的源文件列表（但在 Rust 中直接由源码 `mod` 声明） |

> [!important]
> **核心铁律**
> 1. 放到约定目录里的只有**入口文件**会被 Cargo 自动发现为新 Crate。
> 2. 任何非入口的 `.rs` 文件，只要没有被某个 Crate 的 `mod` 树直接或间接引用，编译器就会**彻底忽略它**（哪怕里面有语法错误也不会报错）。

## 二、Cargo 的 5 类 Target 与自动发现规则

只要遵守下表路径约定，无需在 `Cargo.toml` 中写任何路径配置，Cargo 就会自动注册对应编译目标：

| Target 类型 | 自动发现路径 | 数量上限 | `Cargo.toml` 手动段 | 常用运行/构建命令 |
|---|---|---|---|---|
| **Library（库）** | `src/lib.rs` | **最多 1 个** | `[lib]`（单中括号） | `cargo check --lib` / `cargo test --lib` |
| **Binary（可执行）** | `src/main.rs`、`src/bin/*.rs`、`src/bin/*/main.rs` | 任意多个 | `[[bin]]`（双中括号） | `cargo run --bin <name>` |
| **Example（示例）** | `examples/*.rs`、`examples/*/main.rs` | 任意多个 | `[[example]]` | `cargo run --example <name>` |
| **Integration Test（集成测试）** | `tests/*.rs`、`tests/*/main.rs` | 任意多个 | `[[test]]` | `cargo test --test <name>` |
| **Benchmark（基准测试）** | `benches/*.rs`、`benches/*/main.rs` | 任意多个 | `[[bench]]` | `cargo bench --bench <name>` |

此外，Package 根目录若存在 `build.rs`，Cargo 会自动将其识别为**构建脚本**（在编译本包代码前执行，常用于 C 代码编译、生成链接参数或代码生成；可通过 `[package]` 中的 `build = false` 关闭或 `build = "custom_build.rs"` 改路径）。

### 几条关键细节

- **`src/lib.rs` 与 `src/bin/` 不对称**：一个 Package 可以有多个可执行文件，因此有 `src/bin/` 目录；但一个 Package 最多只有 1 个库，因此**只认单文件 `src/lib.rs`，绝不自动扫描 `src/lib/` 目录**。
- **空目录与辅助文件静默跳过**：`src/bin/p0020-有效的括号/` 下若只有 `question.md` 和 `input1.txt` 而没有 `main.rs`，Cargo 会静默忽略；`src/bin/foo/main.rs` 同级放的 `src/bin/foo/helper.rs` 不会被当成独立 bin，只能被该 `main.rs` 用 `mod helper;` 引入。
- **集成测试的公共辅助模块惯例**：`tests/` 下的每个 `.rs` 都会被当成独立测试 Crate 编译，但 `tests/common/mod.rs`（注意必须是 `mod.rs` 而非 `tests/common.rs`）不会被当成测试入口，专供其他集成测试通过 `mod common;` 复用。
- **库 Crate 名自动规范化**：若 `Cargo.toml` 中 `name = "leetcode-hot100"`，生成的库 Crate 名会自动把连字符 `-` 转为下划线 `_`，即 **`leetcode_hot100`**；而 Binary 目标名保留连字符（如 `p0136-只出现一次的数字`）。

## 三、`Cargo.toml` 手动管理：接管、改名与禁用自动发现

当目录布局不想遵循默认约定、需要重命名目标、或需要产出供 C/嵌入式调用的静态库/动态库时，可在 `Cargo.toml` 中显式配置。

### 1. 自动发现开关与默认运行目标（`[package]` 段）

```toml
[package]
name = "leetcode-hot100"
version = "0.1.0"
edition = "2024"

# 指定裸跑 `cargo run` 时默认执行的 binary（多 bin 项目常用）
default-run = "p0136-只出现一次的数字"

# 精细关闭某一类目标的自动发现（默认均为 true）
# 注意：不存在 `autolib` 开关；是否启用 lib 由 src/lib.rs 或 [lib] 决定
autobins = true
autoexamples = true
autotests = true
autobenches = true
```

### 2. 手动配置唯一库目标 `[lib]`（单中括号）

```toml
[lib]
name = "hot100_utils"             # 覆盖默认库名（代码里用 `use hot100_utils::...;`）
path = "src/utils_root.rs"        # 自定义库根入口文件，不再依赖 src/lib.rs
# crate-type = ["rlib"]           # 默认仅给 Rust 生态链接
# crate-type = ["staticlib"]      # 嵌入式 / C FFI：产出 libxxx.a 供 C 链接器链接
# crate-type = ["cdylib"]         # 产出 libxxx.so / .dll 供外部语言动态加载
```

### 3. 手动配置多个可执行/示例/测试目标 `[[bin]]`（双中括号）

TOML 中双中括号 `[[...]]` 表示**表数组（Array of Tables）**，可以重复声明多项：

```toml
# 只要 autobins 未设为 false，手动 [[bin]] 会与 src/bin/ 自动发现【叠加并存】
# 若要完全接管（只编译手动列出的目标），需在 [package] 中显式设置 autobins = false

[[bin]]
name = "p136"                                    # 起一个简短的运行别名
path = "src/bin/p0136-只出现一次的数字/main.rs"   # 指向任意相对路径

[[bin]]
name = "bench_tool"
path = "tools/bench_tool.rs"                     # 可以脱离 src/bin/ 存放
required-features = ["extra-tools"]              # 仅在开启对应 feature 时编译
```

### 4. 用 `cargo metadata` 眼见为实（权威排查命令）

不确定 Cargo 究竟发现了哪些 Target、每个 Target 的真实名和入口路径是什么时，直接查询 Cargo 自己的解析结果，不要靠猜：

```sh
cargo metadata --no-deps --format-version 1 \
  | python3 -c 'import json, sys; [print(t["kind"], t["name"], "->", t["src_path"]) for t in json.load(sys.stdin)["packages"][0]["targets"]]'
```

在本仓库实测输出如下（可直观看到 `src/lib.rs` 自动变成 `leetcode_hot100`，未写 `main.rs` 的题目录被自动跳过）：

```text
['lib'] leetcode_hot100 -> .../src/lib.rs
['bin'] p0001-两数之和 -> .../src/bin/p0001-两数之和/main.rs
['bin'] p0053-最大子数组和 -> .../src/bin/p0053-最大子数组和/main.rs
['bin'] p0136-只出现一次的数字 -> .../src/bin/p0136-只出现一次的数字/main.rs
```

## 四、Crate 内部的模块管理：`mod`、`mod.rs` 与跨 Crate 引用

### 1. 同 Crate 内挂载文件：`utils.rs` vs `utils/mod.rs`

在 `src/lib.rs` 中写下 `pub mod utils;` 后，`rustc` 只会查找以下**两个位置之一**（二选一，同时存在会直接报冲突错误）：

```text
// 风格 A：Rust 2018+ 现代写法（推荐）          // 风格 B：Rust 2015 传统 mod.rs 写法
src/                                           src/
├── lib.rs          // pub mod utils;          ├── lib.rs          // pub mod utils;
├── utils.rs        // pub mod io;             └── utils/
└── utils/                                         ├── mod.rs      // pub mod io;
    └── io.rs                                      └── io.rs
```

- **语义完全等价**：两种写法的模块路径都是 `leetcode_hot100::utils::io`，`utils.rs` 与 `utils/mod.rs` 的内容也一字不差。
- **选型建议**：现代项目推荐风格 A（编辑器标签栏不会堆满同名 `mod.rs`，单文件演进成目录也无需改名）；若偏好“一个目录打包整个模块、移动目录即移动全部代码”，风格 B 依然完全合法。
- **非常规路径（极少用）**：如果某个模块文件偏偏不在约定位置，可在 `mod` 声明上挂 `#[path = "custom/dir/my_io.rs"] pub mod io;` 强行映射，但工程中通常优先调整目录而非滥用 `#[path]`。

### 2. `src/bin/*` 引用本包 `src/lib.rs` 的正确姿势

因为 `src/lib.rs` 与 `src/bin/*/main.rs` 属于**同一个 Package 下的不同 Crate**，Cargo 会自动让所有 `bin` 隐式依赖本包的 `lib`：

```rust
// --- src/lib.rs ---
pub mod io;                // 挂载 src/io.rs，且必须 pub 才能被外部 bin 看到
pub use io::line_to_vec;   // 可选重导出：让调用方少写一层模块名

// --- src/bin/p0136-只出现一次的数字/main.rs ---
// ❌ 错误：在这里 `crate` 指的是当前 bin 自己，不是 lib.rs
// use crate::io::line_to_vec;

// ✅ 正确：以库 Crate 名（连字符转下划线）作为根路径导入
use leetcode_hot100::io::line_to_vec;
// 若 lib.rs 做了 pub use 重导出，也可简写为：
// use leetcode_hot100::line_to_vec;
```

## 五、两大高频陷阱排查

### 陷阱 1：照搬 `src/bin/` 经验创建 `src/lib/foo.rs`，文件完全不参与编译

1. **真实踩坑链路**：新建了 `src/lib/line2Vec.rs`（里面甚至还没写完语法），运行 `cargo check` 却安静通过、毫无报错；在 IDE 里打开该文件，`rust-analyzer` 顶部提示 `file is not included in module tree`，且在 `main.rs` 中怎么 `use` 都找不到它。
2. **定性**：这是把多二进制目录约定（`src/bin/`）错误类推到库目标导致的**结构性失配陷阱**。
3. **机制根因（Why）**：Cargo 只把单文件 `src/lib.rs` 当成库 Target 根入口，不会扫描 `src/lib/`；同时 `rustc` 永不自动扫描孤立的 `.rs` 文件，脱离 `mod` 树的文件对编译器而言等同于不存在。
4. **源头解法（How）**：建立 `src/lib.rs` 作为唯一库根，将公共工具按功能拆成 `src/io.rs`（或 `src/utils.rs` + `src/utils/io.rs`），并在 `src/lib.rs` 中显式 `pub mod io;` 挂接导出；同时用 `snake_case` 命名文件与函数（如 `line_to_vec`），避开 `non_snake_case` 告警。

### 陷阱 2：手动配置 `Cargo.toml` 时误写 `[bin]` 或与自动发现重名冲突

1. **真实踩坑链路**：想手动指定某个 `main.rs` 时，照着 `[lib]` 顺手写成单中括号 `[bin]`，结果 `cargo check` 和 `rust-analyzer` 直接瘫痪，报错 `invalid type: map, expected a sequence`；改成 `[[bin]]` 后，如果又指向了 `src/bin/` 下同名目标且没关 `autobins`，还可能出现目标重复定义冲突。
2. **定性**：TOML 语法层级误用（单表 vs 表数组）叠加自动发现机制未对齐的配置陷阱。
3. **机制根因（Why）**：Library 最多 1 个，所以 schema 定义 `[lib]` 为单个 Table；Binary 可以有多个，schema 定义 `[[bin]]` 为 Array of Tables。且默认 `autobins = true` 时，手动条目是**追加**而非替换自动发现列表。
4. **源头解法（How）**：
   - 遵循 `src/bin/` 约定时，**直接删掉 `Cargo.toml` 里多余的 `[[bin]]`**，零配置最稳妥。
   - 确需手动接管全部目标时，成对写出 `autobins = false` + `[[bin]]`，并用前文的 `cargo metadata` 命令核对最终 Target 列表。

> [!note]
> **Ref:** [Cargo Targets](https://doc.rust-lang.org/cargo/reference/cargo-targets.html) | [Cargo Manifest: `autobins` & `default-run`](https://doc.rust-lang.org/cargo/reference/manifest.html#the-autobins-field) | [The Rust Reference: Modules](https://doc.rust-lang.org/reference/items/modules.html) | [关联笔记 · Cargo 工程管理与刷题排障杂记](01-杂记.md)
