# file-killer
**版本：v1.2 源码构建版**  
**平台：Windows 10/11 x64（实际功能受 Windows 版本、策略和硬件能力限制）**  
**技术栈：C# / WPF / .NET 10**

DFA Guard Professional 是独立的 Windows 安全管理工具，与 DFA Network **完全独立**，不依赖 DFA Network，也不共享其运行环境。

> **当前版本定位：安全评估与管理原型。** 本项目不是经过独立审计或认证的安全产品。请先在测试环境验证，不要把未经验证的恢复凭据交给本程序管理。

## 目录

- [功能范围](#功能范围)
- [当前版本边界](#当前版本边界)
- [运行要求](#运行要求)
- [获取源码与编译](#获取源码与编译)
- [运行自测试](#运行自测试)
- [模块结构](#模块结构)
- [Breakaway Key 与 BKKP](#breakaway-key-与-bkkp)
- [安全使用注意事项](#安全使用注意事项)
- [故障排查](#故障排查)
- [版本记录](#版本记录)

## 功能范围

### 1. 紧急隐私保护基线

- 提供 Windows 会话锁定能力。
- 对符合条件的 BitLocker 数据卷提供锁定管理入口，并要求人工确认。
- 不将磁盘擦除、恢复密钥删除或其他不可逆操作绑定到快捷键。

### 2. 磁盘发现（只读）

- 枚举物理磁盘与分区信息。
- 展示磁盘类型、容量、状态及风险提示。
- 支持导出磁盘盘点报告。
- 发现流程不执行格式化、分区修改或数据擦除。

### 3. 安全态势检查（只读）

- 查询 Windows 版本信息。
- 查询 TPM 状态。
- 检查 Secure Boot 状态（取决于启动模式及系统权限）。
- 查询 VBS / Device Guard 相关状态。
- 查询 BitLocker 卷状态与电源能力。

检测结果是系统当前报告的信息，不等同于渗透测试或硬件安全认证。

### 4. BKKP v1.0 加密核心

- 使用 AES-256-GCM 对恢复凭据包进行认证加密。
- 使用 PBKDF2-HMAC-SHA256 从用户口令派生加密密钥。
- 使用随机 salt 和 nonce。
- 对错误口令、密文篡改和截断数据进行拒绝处理。

当前仅包含加密包核心和自测试项目，尚未实现完整 USB 设备管理、物理断裂传感器或 BitLocker 恢复流程。

## 当前版本边界

| 能力 | v1.2 状态 |
|---|---|
| WPF 桌面界面 | 已包含源码，需在 Windows/.NET SDK 环境编译验证 |
| 物理磁盘发现 | 只读原型 |
| TPM / Secure Boot / VBS 检查 | 只读查询 |
| BitLocker 状态查询 | 已有管理代码，实际行为需在目标 Windows 环境验证 |
| BKKP 加密包核心 | 已包含源码与自测试项目 |
| USB-A 设备自动识别 | 尚未完成 |
| USB 凭据包安全写入与回读 | 尚未完成 |
| 电路断裂检测 | 尚未实现；普通 USB 断开不能证明发生物理折断 |
| BitLocker 恢复密钥导入/导出 | 尚未完成 |
| 自动开启全盘加密 | 未实现 |
| 磁盘安全擦除 | 未实现 |
| TPM 清除或固件修改 | 未实现 |

**不要将“设备断开”解释为“设备已折断”。** USB 断开也可能由正常拔出、接触不良、供电问题或控制器故障造成。

## 运行要求

- Windows 10 或 Windows 11；建议使用仍处于支持期并持续安装安全更新的 Windows 版本。
- .NET 10 SDK（Windows x64）。
- Windows PowerShell 及 Storage 模块，用于磁盘发现功能。
- 部分系统信息需要管理员权限；普通用户权限下某些查询可能不可用。
- WPF 应用必须在 Windows 上构建和运行。

Windows 10 已结束常规支持。继续使用时，应自行确认设备是否符合适用的扩展安全更新（ESU）条件，并规划迁移到受支持的 Windows 版本。

## 获取源码与编译

1. 解压源码 ZIP。
2. 在 Windows 上安装 .NET 10 SDK。
3. 打开 PowerShell，切换到解压后的项目根目录（即包含 `build-and-test.ps1` 的目录）。
4. 执行：

```powershell
 dotnet --info
 .\build-and-test.ps1
```

脚本会依次：

1. 构建 WPF 应用 `PanicGuard.App`（输出程序集名称为 `DFA.Guard.Professional`）。
2. 运行 `PanicGuard.SelfTest` 中的 BKKP 自测试。

也可以单独构建 WPF 项目：

```powershell
 dotnet build .\src\PanicGuard.App\PanicGuard.App.csproj -c Release
```

单独运行 BKKP 自测试：

```powershell
 dotnet run --project .\src\PanicGuard.SelfTest\PanicGuard.SelfTest.csproj -c Release
```

若构建失败，请保存完整错误输出，包括第一条 `error` 及其上下文；不要只提供最后一行摘要。

## 运行自测试

自测试项目位于：

`src/PanicGuard.SelfTest/`

测试覆盖范围以当前 `Program.cs` 实际实现为准，目标包括：

- 加密后解密的往返一致性。
- 错误口令拒绝。
- 密文或认证数据被篡改时拒绝。
- 截断或格式不合法的数据包拒绝。

自测试通过仅表示这些测试场景通过，不代表代码经过独立密码学审计，也不代表真实 USB 介质或 BitLocker 恢复流程已经验证。

## 模块结构

```text
src/dfa-guard-professional-v1/
├── docs/
│   ├── BKKP-v1.0.md
│   ├── DISK-DISCOVERY.md
│   ├── SECURITY-BOUNDARIES.md
│   └── SECURITY-POSTURE.md
├── src/
│   ├── PanicGuard.App/             # WPF 桌面应用
│   ├── PanicGuard.Core/            # 核心模型与协议逻辑
│   ├── PanicGuard.Infrastructure/  # Windows 系统集成
│   └── PanicGuard.SelfTest/        # 自测试程序
├── build-and-test.ps1
└── README.md
```

## Breakaway Key 与 BKKP

本项目采用已确认的硬件方向：

- 接口：USB-A。
- 安全芯片：不使用独立安全芯片，采用软件加密。
- 折断结构：电路断开型（Circuit）。

当前实现只提供 BKKP 加密凭据包的核心代码，不代表已经完成相应硬件。普通 USB 闪存的 NAND 芯片可能在外壳或电路断开后仍可被专业设备读取，因此必须依赖强加密保护数据，不能把断路当作安全擦除。

建议真实使用前至少具备一份与 Breakaway Key 分开保管、且已实际验证可用的独立恢复备份。不要让 Breakaway Key 成为唯一恢复凭据副本。不要把 BitLocker 恢复密码、PIN、口令或密钥写入 issue、普通日志、截图或聊天记录。

## 安全使用注意事项

1. 初次运行前先备份重要数据，并确认 BitLocker 恢复密钥可用。
2. 不要在未验证恢复密钥备份前启用或修改 BitLocker 保护器。
3. 不要在本原型中执行 TPM 清除、固件修改或磁盘擦除；这些功能不属于当前版本。
4. 不要将唯一恢复密钥保存在同一台电脑或同一支 USB 设备中。
5. 断开 USB 设备时，应用只能记录连接状态变化，不能据此自动判定物理折断。
6. 不要将本软件视为杀毒软件、EDR、硬件安全模块或独立安全审计的替代品。
7. 真实恢复凭据接入前，应先使用虚构测试数据完成加密、回读、备份和恢复演练。

## 故障排查

### 找不到 `dotnet`

安装 .NET 10 SDK，重新打开 PowerShell，然后执行 `dotnet --info` 确认 SDK 已被识别。

### 磁盘列表为空或查询失败

确认 Windows PowerShell 的 Storage 模块可用，并尝试以管理员身份运行。不要为了让扫描通过而修改磁盘分区或格式化磁盘。

### Secure Boot 查询不可用

可能与传统 BIOS/Legacy 启动、固件实现或权限有关。将其记录为“无法查询”，不要直接推断为安全启动已关闭或硬件不支持。

### BitLocker 状态查询失败

确认 Windows 版本、BitLocker 功能组件和当前权限。先使用 Windows 自带的 `manage-bde -status` 进行只读交叉检查。

## 版本记录

### v1.2 — 源码构建版

- 整合磁盘发现、安全态势检查和 BKKP 加密核心。
- 增加 BKKP 自测试项目。
- 维持磁盘发现与安全态势检查的只读边界。
- 尚未完成真实 USB 设备读写和 BitLocker 恢复工作流。

---

**项目原则：先检测、先备份、先验证；任何可能造成数据不可恢复的操作都不得静默执行。**
