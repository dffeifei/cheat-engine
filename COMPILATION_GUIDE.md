# Cheat Engine 完整编译指南 (Compilation Guide)

本指南将指导您如何从源码重新编译整个 Cheat Engine 项目，包括内核驱动 (Kernel Driver) 和主应用程序 (Main Application)。

## 1. 环境准备 (Prerequisites)

在开始编译之前，请确保您的开发环境已安装以下工具：

### 1.1 主程序开发环境

* **Lazarus IDE**: 用于编译 Pascal 代码。
  * 推荐版本: 最新稳定版 (通常包含 FPC 3.2.2 或更高)。
  * 下载地址: [Lazarus 官网](https://www.lazarus-ide.org/)
  * 安装时请选择包含 **cross-compiler (64-bit)** 的版本，以便在 64 位系统上编译 32 位和 64 位程序。

### 1.2 驱动开发环境

* **Visual Studio**: 用于编译 C/C++ 驱动代码。
  * 推荐版本: Visual Studio 2019 或 2022。
  * 工作负载: 必须安装 "Desktop development with C++" (使用 C++ 的桌面开发)。
* **Windows Driver Kit (WDK)**: 用于构建内核驱动。
  * 必须与您的 Visual Studio 版本和 Windows SDK 版本匹配。
  * 下载地址: [Microsoft WDK 文档](https://docs.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)

---

## 2. 编译内核驱动 (Compiling Kernel Driver)

内核驱动是 Cheat Engine 的核心组件，负责高权限内存访问。

1. **打开项目**:
   
   * 使用 Visual Studio 打开 `h:\code\my-app\ce\cheat-engine\DBKKernel\DBKKernel.sln`。

2. **配置构建目标**:
   
   * 在工具栏中选择构建配置:
     * **Configuration**: `Release` (发布版)
     * **Platform**: `x64` (针对 64 位系统) 或 `Win32` (针对 32 位系统)。通常现代系统主要需要 `x64`。

3. **修改代码 (如果尚未修改)**:
   
   * 确保 `DBKDrvr.c` 中的代码已包含特征码混淆修改 (如服务名、设备名等)。

4. **构建**:
   
   * 点击菜单 `Build` -> `Build Solution` (生成 -> 生成解决方案)。
   * 如果编译成功，输出文件通常位于 `DBKKernel\x64\Release\DBK64.sys` (具体路径取决于项目设置)。

5. **数字签名 (重要)**:
   
   * 现代 Windows (尤其是 Windows 10/11 x64) 强制要求驱动必须有有效的数字签名才能加载。
   * 如果您没有 EV 证书，您需要在测试模式下运行 Windows (`bcdedit /set testsigning on`) 并使用测试证书签名。

---

## 3. 编译主应用程序 (Compiling Main Application)

主程序是用户交互的 GUI 界面。

1. **打开项目**:
   
   * 启动 Lazarus IDE。
   * 点击 `File` -> `Open`，选择 `h:\code\my-app\ce\cheat-engine\Cheat Engine\cheatengine.lpr`。
   * *注意*: 首次打开可能会提示扫描包含文件或包，确认即可。

2. **检查依赖**:
   
   * 如果 Lazarus 提示缺少某些包 (Package)，通常可以在 `Cheat Engine` 源码目录下的 `cepack` 或其他子目录中找到对应的 `.lpk` 文件进行安装。
   * Cheat Engine 自身包含了一些自定义控件，可能需要先编译/安装这些包。

3. **配置构建模式**:
   
   * 点击菜单 `Project` -> `Project Options` (项目 -> 项目选项)。
   * 在 `Compiler Options` (编译器选项) -> `Build modes` (构建模式) 中，选择 `Release` 或 `Optimized` 模式 (如果有)。
   * 或者直接在 IDE 工具栏上的构建模式下拉框中选择 `Release`。
   * **目标 CPU/OS**:
     * Target OS: `Win64` (推荐) 或 `Win32`。
     * Target CPU: `x86_64` (推荐) 或 `i386`。

4. **混淆检查**:
   
   * 确保 `MainUnit2.pas` 和 `MainUnit.lfm` 等文件已包含之前的混淆修改 (如标题改为 "System Debugger")。

5. **编译**:
   
   * 点击菜单 `Run` -> `Build` (运行 -> 构建)，或按 `Shift+F9`。
   * 编译成功后，可执行文件 `Cheat Engine.exe` (或项目配置的输出名) 将生成在 `Cheat Engine\bin` 目录或源码同级目录。

---

## 4. 组装与运行 (Assembly & Running)

1. **文件放置**:
   
   * 将编译好的 `Cheat Engine.exe` (主程序) 放在目标目录。
   * 将编译好的 `DBK64.sys` (驱动) 重命名为 **`hwsysdrv.sys`**，并放在同一目录下。
   * (可选) 如果您编译了 Ultimap 驱动，请将其重命名为 **`hwsysulmap.sys`**。
   * *重要*: 源码中的 `DBK32functions.pas` 已被修改为加载这些新名称的驱动文件。如果不重命名，驱动将无法加载。

2. **测试运行**:
   
   * 右键以**管理员身份运行**主程序。
   * 检查窗口标题是否为您修改后的名称 (如 "System Debugger")。
   * 尝试附加到一个进程，观察驱动是否成功加载 (如果驱动加载失败，通常会提示权限问题或驱动加载错误)。

3. **故障排除**:
   
   * **驱动无法加载**: 检查是否已禁用驱动强制签名 (测试模式)，或驱动是否已正确签名。
   * **Lazarus 编译错误**: 检查是否缺少第三方库或路径配置错误。

---

**提示**: 此文档建议保存为 `COMPILATION_GUIDE.md` 供后续参考。
