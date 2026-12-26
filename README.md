<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="ollvm-rust — 面向 Rust 与 LLVM 18+ 的 C++ IR 代码混淆插件" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

![LLVM](https://img.shields.io/badge/LLVM-18%2B%20Pass%20Plugin-F97316?style=flat-square&logo=llvm&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Target](https://img.shields.io/badge/Target-Rust%20%2F%20LLVM%20IR-DEA584?style=flat-square&logo=rust&logoColor=black)

<p>
  <strong>面向 Rust 与 LLVM 18+ 的 IR 级代码混淆插件（<code>LLVMObfuscationx</code>）</strong><br>
  基于 C++17 与 LLVM New Pass Manager 构建，集成 7 项多级强度 IR 混淆 Pass、AES-CTR 伪随机引擎与函数级注解开关。
</p>

<p>
  <a href="#混淆-pass-一览">混淆 Pass 一览</a> ·
  <a href="#架构与执行管线">架构与执行管线</a> ·
  <a href="#构建指南">构建指南</a> ·
  <a href="#参数与注解控制">参数与注解控制</a> ·
  <a href="#项目结构">项目结构</a>
</p>

</div>

---

## 混淆 Pass 一览

插件通过 `ObfuscationPassManager` 按固定顺序调度 7 项 LLVM IR 混淆 Pass，并配合 `LegacyLowerSwitch` 与基于 AES-128 CTR 的 `CryptoUtils` 伪随机引擎完成变换：

| 顺序 | Pass 实现 | 命令行开关 | 强度等级参数 | 注解标识 | 变换机制 |
| :---: | --- | --- | --- | :---: | --- |
| 1 | **ConstantIntEncryption** | `-irobf-cie` | `-level-cie` | `cie` | 展开 `ConstantExpr`，将整型常量拆分并存入私有全局变量，按 `0..3` 级生成减法/异或/乘法/取反掩码运行时解密指令。 |
| 2 | **ConstantFPEncryption** | `-irobf-cfe` | `-level-cfe` | `cfe` | 按位宽将浮点常量 `bitcast` 为整型后应用 `0..3` 级加密逻辑，运行时解密再 `bitcast` 还原。 |
| 3 | **StringEncryption** | `-irobf-cse` | `-level-cse` | `cse` | 收集常量 C 字符串，生成 16–32 字节随机密钥与链式字节加密表，注入带状态位 (`dec_status_*`) 的按需解密函数与初始化函数。 |
| 4 | **Flattening** | `-irobf-cff` | `-level-cff` | `fla` | 先后运行 `LegacyLowerSwitch`，将多基本块控制流改写为 `loopEntry -> switch(switchVar) -> loopEnd` 分发循环，采用 AES 混淆 32/64 位状态值并调用 `fixStack` 降级寄存器/PHI。 |
| 5 | **IndirectBranch** | `-irobf-indbr` | `-level-indbr` | `indbr` | 拆分临界边，打乱条件分支目标存入加密 `BlockAddress` 表 (`*_IndirectBrTargets*`)，运行时计算真实地址并以 `IndirectBrInst` 替换。 |
| 6 | **IndirectCall** | `-irobf-icall` | `-level-icall` | `icall` | 收集非 intrinsic 直接调用目标并打乱存入加密函数指针表 (`*_IndirectCallees*`)，运行时动态解算目标函数指针并改为间接调用。 |
| 7 | **IndirectGlobalVariable** | `-irobf-indgv` | `-level-indgv` | `indgv` | 降级 `ConstantExpr`，跳过 TLS 与 DLL Import 变量及异常垫片，将全局变量地址加密存入 `*_IndirectGVars*` 表并在使用处动态还原。 |

> [!NOTE]
> `ObfOpt` 将强度等级钳制在 **`0..3`** 四个级别（2-bit 存储），等级越高密钥混淆链越复杂：
> - **Level 0**：单一加密偏移 / 减法密钥
> - **Level 1**：全局 XOR 密钥叠加
> - **Level 2**：基于索引或密钥的乘法 + XOR 混合
> - **Level 3**：逐项独立 XOR 密钥数组 + 取反异或掩码保护

---

## 架构与执行管线

插件通过 `llvmGetPassPluginInfo` 注册 New Pass Manager 管线名称 `irobf`（同时通过 `obfuscation/obfuscation.def` 导出 Windows DLL 符号），触发 `ObfuscationPassManagerPass` 依次执行全部启用的 Pass：

```mermaid
flowchart LR
    IR["LLVM IR Module (rustc / clang / opt)"] --> Plugin["LLVMObfuscationx (llvmGetPassPluginInfo)"]
    Plugin --> PM["ObfuscationPassManager (irobf)"]

    subgraph DataPasses["1. 常量与数据混淆"]
        direction TB
        CIE["ConstantIntEncryption (-irobf-cie)"] --> CFE["ConstantFPEncryption (-irobf-cfe)"]
        CFE --> CSE["StringEncryption (-irobf-cse)"]
    end

    subgraph ControlPasses["2. 控制流与间接化"]
        direction TB
        CFF["Flattening + LegacyLowerSwitch (-irobf-cff)"] --> INDBR["IndirectBranch (-irobf-indbr)"]
        INDBR --> ICALL["IndirectCall (-irobf-icall)"]
        ICALL --> INDGV["IndirectGlobalVariable (-irobf-indgv)"]
    end

    PM --> DataPasses
    DataPasses --> ControlPasses
    ControlPasses --> Out["Obfuscated LLVM IR"]
```

---

## 构建指南

### 环境要求

- **CMake** >= `3.20`
- 支持 **C++17** 的编译器（Clang / GCC / MinGW / MSVC）
- **LLVM** >= `18` 开发包（含 `lib/cmake/llvm` 配置文件；若用于 `rustc` 加载，需与对应 `rustc` 内置 LLVM 主版本匹配）

### 编译动态库

```bash
# 指定 LLVM 安装目录（默认缓存提示路径为 /opt/homebrew/opt/llvm）
cmake -B build -S . \
  -DCMAKE_BUILD_TYPE=Release \
  -DLT_LLVM_INSTALL_DIR=/path/to/llvm

cmake --build build --parallel
```

构建完成后将在 `build/obfuscation/` 下生成动态插件库：

- Linux: `libLLVMObfuscationx.so`
- macOS: `libLLVMObfuscationx.dylib`
- Windows: `LLVMObfuscationx.dll`（使用 GNU/MinGW 编译时，`obfuscation/CMakeLists.txt` 会自动静态链接 `libgcc`、`libstdc++` 与 `winpthread`）

### 通过 `opt` 或 `rustc` 加载

```bash
# 使用 LLVM opt 对 bitcode / IR 文件运行混淆管线
opt -load-pass-plugin=./build/obfuscation/libLLVMObfuscationx.so \
    -passes="irobf" \
    input.ll -o output.bc
```

对于匹配相同 LLVM 版本的 Nightly `rustc`，可通过 LLVM 插件参数将 `irobf` 接入编译管线：

```bash
RUSTFLAGS="-Z llvm-plugins=/abs/path/to/libLLVMObfuscationx.so -C passes=irobf" \
  cargo +nightly build --release
```

---

## 参数与注解控制

### 命令行选项（`llvm::cl::opt`）

源码中所有混淆开关默认初始化为启用（`cl::init(true)`），可在加载插件时通过 LLVM CLI 参数开关或调整默认等级（例如 `-irobf-cff=false`、`-level-indbr=2`）：

| 开关参数 | 默认值 | 等级参数 | 默认值（钳制后） |
| --- | :---: | --- | :---: |
| `-irobf` | `true` | — | — |
| `-irobf-cie` | `true` | `-level-cie` | `30` (`3`) |
| `-irobf-cfe` | `true` | `-level-cfe` | `30` (`3`) |
| `-irobf-cse` | `true` | `-level-cse` | `30` (`3`) |
| `-irobf-cff` | `true` | `-level-cff` | `300` (`3`) |
| `-irobf-indbr` | `true` | `-level-indbr` | `30` (`3`) |
| `-irobf-icall` | `true` | `-level-icall` | `30` (`3`) |
| `-irobf-indgv` | `true` | `-level-indgv` | `30` (`3`) |

> [!TIP]
> 在 New Pass Manager 管线字符串中，也支持嵌套元素语法（如 `irobf<irobf-indbr,irobf-icall,irobf-indgv,irobf-cff,irobf-cse>`）。

### 函数级细粒度注解

`ObfuscationOptions::toObfuscate` 读取 LLVM 模块中的 `llvm.global.annotations` 全局变量，支持按函数覆盖全局配置：

- **`+<attr>`**：为当前函数开启指定 Pass（如 `+fla`、`+indbr`、`+cie`）
- **`-<attr>`**：为当前函数禁用指定 Pass（如 `-fla`、`-icall`）
- **`^<attr> = <0..3>`**：为当前函数单独设定强度等级（如 `^indbr = 2`）

同一函数若同时存在 `+attr` 与 `-attr` 或重复设定 `^attr`，插件将发出 `DiagnosticInfoUnsupported` 诊断并跳过该函数的对应混淆。

---

## 项目结构

```text
ollvm-rust/
├── CMakeLists.txt                       # 顶层 CMake 配置（要求 CMake 3.20+、LLVM 18+、C++17）
└── obfuscation/
    ├── CMakeLists.txt                   # LLVMObfuscationx 动态库目标配置
    ├── obfuscation.def                  # Windows DLL 导出定义（llvmGetPassPluginInfo）
    ├── ObfuscationPassManager.cpp       # New Pass Manager 插件注册、CLI 选项与调度器
    ├── ObfuscationOptions.cpp           # llvm.global.annotations 解析与函数级开关/等级控制
    ├── ConstantIntEncryption.cpp        # 整型常量加密 Pass (0..3 级)
    ├── ConstantFPEncryption.cpp         # 浮点常量加密 Pass (0..3 级)
    ├── StringEncryption.cpp             # 常量字符串加密与按需解密注入 Pass
    ├── Flattening.cpp                   # 控制流平坦化 Pass
    ├── LegacyLowerSwitch.cpp            # Switch 降级辅助 Pass
    ├── IndirectBranch.cpp               # 间接跳转混淆 Pass (0..3 级)
    ├── IndirectCall.cpp                 # 间接调用混淆 Pass (0..3 级)
    ├── IndirectGlobalVariable.cpp       # 间接全局变量访问 Pass (0..3 级)
    ├── CryptoUtils.cpp                  # AES-128 CTR 伪随机数与状态混淆引擎
    ├── Utils.cpp                        # fixStack、fixEH、ConstantExpr 降级/展开工具
    └── include/                         # 对应头文件目录
```

---

## 致谢与说明

- 本项目中的 `CryptoUtils`、`Flattening` 与 `LegacyLowerSwitch` 沿用了 LLVM / Obfuscator-LLVM 社区的经典基础设施（源码头部保留 University of Illinois Open Source License 声明），并适配至 LLVM 18+ 新版 Pass 插件接口。
