---
title: just 命令运行器
tags: [just, Rust, Makefile, Monorepo, CI]
note_types: document
created: 2026-12-18
updated: 2026-12-18

---

# just 命令运行器

just 是一个用 Rust 实现的命令运行器。项目把构建、测试、发布等操作定义成任务（recipe），开发者和 CI 通过 `just <task>` 调用。多个子项目可以各自定义同名任务，用 `just <scope>::<task>` 指定执行范围。各子项目沿用自己的语言工具链。

## Recipe 定义

在项目根目录创建 `justfile`，每个任务由任务名、可选参数、前置依赖和缩进的命令组成。默认情况下，just 从当前目录向上查找 `justfile`，并在该文件所在目录执行命令。

### 基本语法

以一个 Rust 项目为例，下面的 `justfile` 提供编译、测试和提交前检查三个入口。

```just
set positional-arguments

default:
    @just --list

# 编译
build:
    cargo build

# 运行测试，可追加筛选条件
test *args:
    cargo test "$@"

# 提交前检查
check: fmt-check test

fmt-check:
    cargo fmt --check
```

```bash
just                 # 执行首个任务，这里列出可用命令
just build           # 编译
just test parser     # 运行名称中包含 parser 的测试
just check           # 检查格式，再运行全部测试
```

- **任务名**　冒号左侧的第一个字段。上例中的 `build`、`test`、`check` 都是项目自定义名称。
- **任务体**　冒号下方缩进的命令。`@` 关闭该行命令的回显，保留程序输出。
- **帮助文本**　任务定义上方紧邻的注释会显示在 `just --list` 中。

### 任务依赖

`check: fmt-check test` 声明了两个前置任务。just 按从左到右的顺序执行，格式检查失败时停止。像 `check` 这样只组合已有任务的 recipe 可以省略任务体。

熟悉 Makefile 的开发者可以把 recipe 类比为 `.PHONY` 目标。连续执行两次 `just build`，just 每次都会调用 `cargo build`，由 Cargo 判断哪些 crate 需要重新编译。已有 Makefile 的项目也可以在 `build` 中直接调用 `make`，沿用原有文件依赖。

### 变量与参数

`:=` 定义变量，`{{…}}` 在执行命令前展开变量或表达式。任务参数声明在任务名和冒号之间。

```just
set positional-arguments

app := "demo"

# 默认使用开发配置
compile profile="dev":
    cargo build --package "{{app}}" --profile "$1"
```

在包含 `demo` 包的 Cargo 工作区执行 `just compile release`，实际调用 `cargo build --package demo --profile release`。这里的包名来自文件内变量，构建配置来自调用者。

| 形参声明 | 含义 | 调用示例 |
| --- | --- | --- |
| `fetch platform channel:` | 两个必填参数 | `just fetch windows online` |
| `compile profile="dev":` | 省略时取默认值 | `just compile` |
| `test *args:` | 零个或多个参数 | `just test parser` |
| `verify +recipes:` | 至少一个参数 | `just verify check test` |

启用 `set positional-arguments` 后，Shell 中的 `"$1"`、`"$2"` 分别对应第一、第二个参数。`"$@"` 将全部参数逐个转发，保留含空格的参数边界。

### Shell 执行环境

普通 recipe 每行默认启动独立的 Shell。把 `cd web` 和 `bun run build` 分成两行，第二行仍从原目录执行。需要共享工作目录时，可将命令写在同一行。

```just
web-build:
    cd web && bun run build
```

## mod 模块

**调用格式**　`just <scope>::<task> [args...]`

- `scope` 是根文件中用 `mod` 注册的模块名。
- `task` 是该模块内定义的 recipe 名。
- `args` 按该 recipe 的形参传入。

以 BazaarPlusPlus 为例，站点、分析工具和游戏模组都提供 `test`，通过模块名选择要测试的子项目。

```bash
just site::test       # TypeScript 站点
just analyzer::test   # Python 分析工具
just mod::test        # C# 游戏模组
```

### 模块声明

根目录 `JUSTFILE` 使用 `mod <scope> '<path>'` 注册模块。模块名由项目指定，可以与目录名不同。

```just
mod site 'bazaarplusplus-site/site.just'
mod analyzer 'bazaarplusplus-analyzer/analyzer.just'
mod mod 'bazaarplusplus-mod/mod.just'
```

以 `just analyzer::test` 为例，just 通过 `analyzer` 找到 `bazaarplusplus-analyzer/analyzer.just`，在该文件所在目录执行 `test`。模块内直接写本项目的命令，无需先切换目录。

```just
# bazaarplusplus-analyzer/analyzer.just
test:
    uv run --locked pytest
```

第三行 `mod mod` 中，前一个 `mod` 是声明关键字，后一个 `mod` 是游戏模组的模块名。

### 跨模块依赖

根任务可以用完整的模块路径引用子任务。沿用上面的声明，在根文件增加一条任务即可组合三套测试。

```just
test: site::test analyzer::test mod::test
```

此时 `just test` 按顺序运行三套测试，`just analyzer::test` 只运行 Python 测试。各模块可以独立调整内部工具链，根任务只依赖模块名和任务名。

## 跨平台执行

### Shell 与工具链

同一份 `justfile` 可以在 Linux、macOS 和 Windows 上使用。移植时需要核对 recipe 调用的 Shell、外部程序和路径。比如 `cargo build` 在三个平台上都能使用，而 `"$@"` 依赖兼容的 Shell 参数语义。

BazaarPlusPlus 在根文件和各模块分别指定 Bash。Windows 环境也需要能从 PATH 找到 `bash`，以及对应任务使用的 Bun、.NET SDK 或 uv。

```just
set shell := ["bash", "-euo", "pipefail", "-c"]
set positional-arguments
```

### CI 平台矩阵

以[yceachan/bazaarPlusPlus community-Linux-Porton-CI](https://github.com/yceachan/BazaarPlusPlus/blob/0048109e10a56d2be840cfe8c17c858c6e77ab0e/.github/workflows/community-mod-checks.yml#L51-L84) 为分析对象，用 GitHub Actions 矩阵选择运行环境，用 recipe 参数选择游戏程序集。两者分别控制命令在哪里执行、处理哪份输入。

| 运行环境 | 获取正式服快照 |
| --- | --- |
| Windows | `just mod::fetch windows online` |
| macOS | `just mod::fetch macos online` |

两端获取各自的快照后，复用同一组验证命令。

```bash
just verify mod::check mod::test
just verify mod::test-performance
```

这里的 `verify` 是根文件定义的任务，后面的模块路径作为参数传给项目脚本。脚本负责串行执行、保存日志和记录提交 SHA。

```just
verify +recipes:
    bun scripts/verify.ts "$@"
```

## 命令速查

Fedora 可用 `sudo dnf install just` 安装，已有 Rust 工具链时也可用 `cargo install just --locked`。

| 命令 | 用途 |
| --- | --- |
| `just --init` | 在当前目录生成起始文件 |
| `just <task>` | 调用根任务 |
| `just <scope>::<task>` | 调用指定模块的任务 |
| `just -l` | 列出任务、参数和说明 |
| `just --list --list-submodules` | 展开子模块任务 |
| `just --show mod::check` | 查看指定任务定义 |
| `just -n mod::check` | 展开依赖，预览 Shell 命令 |
| `just --fmt` | 格式化当前 justfile |
| `just --justfile path/to/file --list` | 指定任务文件并列出命令 |

`just -n` 的预览范围到 recipe 调用的外部命令为止。若输出为 `bun scripts/verify.ts "$@"`，后续调度逻辑需查阅该脚本。

> [!note]**Ref:** [just 中文手册](https://just.systems/man/zh/) | [just 源码](https://github.com/casey/just)  
> **工程实例**　[BazaarPlusPlus 根任务](https://github.com/yceachan/BazaarPlusPlus/blob/0048109e10a56d2be840cfe8c17c858c6e77ab0e/JUSTFILE) | [Mod 模块](https://github.com/yceachan/BazaarPlusPlus/blob/0048109e10a56d2be840cfe8c17c858c6e77ab0e/bazaarplusplus-mod/mod.just) | [社区 CI](https://github.com/yceachan/BazaarPlusPlus/blob/0048109e10a56d2be840cfe8c17c858c6e77ab0e/.github/workflows/community-mod-checks.yml#L78-L84)
