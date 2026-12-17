# ELab 电气实验室

[English](README.en.md) · [起保停实验指南](docs/quick-start.md#motor-startstop-zh) · [平台与下载](#download-elab) · [版本记录](CHANGELOG.md#zh-cn) · [问题反馈](docs/feedback.md#zh-cn)

**画出控制回路，在三维实验台上验证它。**

ELab 面向电气设计、自动化教学和职业实训。你可以在同一个工程里绘制原理图、操作虚拟设备、观察电路响应，也可以让本地 AI 帮你梳理排查思路。

![ELab 三维实验台，展示电气安装板、传送带、电动机和按钮站](media/windows/lab.png)

*三相异步电动机起保停实训装置。本文图片均截自 Windows 亮色主题下的 ELab 桌面程序，点击图片可查看细节。*

<a name="core-capabilities"></a>

## 原理图设计

从元件库选取断路器、接触器和电动机，放置到图纸上，再从端子引出导线。修改线号和设备属性后，使用设计校验定位接线或引用问题。

![图纸设计工作区与三相电动机控制原理图](media/windows/schematic.png)

读这张图时，先沿左侧三相线路找到接触器 **KM1** 和热继电器 **FR1**，再到右侧找到停止按钮 **SB2** 与启动按钮 **SB1**。工程较大时，可以把主回路、控制回路和指示回路拆到不同图纸上，通过跨页引用追踪同一设备的线圈与触点。

<a name="product-demo"></a>

## 实时仿真与虚拟实训

**松开启动按钮后，电动机为什么还能继续转？** 在案例库中创建起保停案例副本，打开实时仿真，用右侧操作台做两组对照实验。

<img align="right" width="265" alt="实时仿真操作台的断路器、热继电器和按钮" src="media/windows/controls.png">

### 实验一 · 观察自保持

1. 合上 QF1，按下 SB1，观察 KM1 吸合与电动机 M1 启动。
2. 松开 SB1，找到与它并联的 KM1 辅助触点 13–14。此时触点已经闭合，线圈仍然得电。
3. 按下 SB2，观察 KM1 释放，M1 停止。

### 实验二 · 比较两种停机

再次启动电动机，这次让 FR1 脱扣。暂停仿真，用单步和事件时间线追踪变化。两次实验中电动机都停了，最先断开的触点分别是哪一个？

[查看实验步骤与预期结果](docs/quick-start.md#motor-startstop-zh)

<br clear="right">

## AI 辅助设计与排查

配置本地模型后，在 **AI 辅助** 中打开对话，选择需要提供的工程上下文。描述具体操作和观察结果，让 AI 给出可以逐项验证的建议。

![AI 辅助工具栏中的对话、设计概览与工程检查入口](media/windows/ai.png)

> **示例提问**　按住 SB1 时电动机能转，松手就停。请从 KM1 辅助触点、并联支路和线圈供电三个方面，列出检查顺序和每一步的预期现象。

回到原理图核对端子和连接，再用单步仿真验证判断。AI 建议需要结合实际图纸和仿真结果复核。

## 从图纸到工程交付

- **安装板布置**　规划导轨、线槽和设备位置，检查重叠与越界。
- **工程核对**　搜索设备表、端子表和连接表，按位号检查图纸与接线记录。
- **评审归档**　导出 SVG 原理图和 CSV 报表，供设计评审、课堂讲解和实训复盘使用。

<a name="download-elab"></a>

## 跨平台与信创适配

| 目标平台 | 处理器架构 | 公开发行状态 |
| --- | --- | --- |
| Windows | x64、ARM64 | 发行准备中 |
| Linux | x64、ARM64 | 发行准备中 |
| macOS | Intel x64、Apple Silicon ARM64 | 发行准备中 |

**信创环境**　面向国产操作系统与处理器组合，重点验证中文图纸显示、工程打开与保存、实时仿真和报表导出。具体发行版、处理器型号及兼容性认证尚待确认。院校或企业可通过[适配需求反馈](https://github.com/Auspicore/ELab/issues/new/choose)提供系统版本、处理器型号及典型实验场景。

<a name="release-history"></a>

公开桌面安装包仍在准备中。[GitHub Releases](https://github.com/Auspicore/ELab/releases) · [下载指南](docs/download.md#zh-cn) · [安装与校验](docs/installation.md#zh-cn)

<a name="feedback-and-licensing"></a>

## 反馈问题与商业授权

通过 GitHub Issues 提交问题或功能建议。商业合作、商业授权及院校授权联系方式待公布。[选择反馈类型](https://github.com/Auspicore/ELab/issues/new/choose) · [反馈指南](docs/feedback.md#zh-cn) · [私密漏洞报告](SECURITY.md#security-zh-cn) · [常见问题](docs/faq.md#zh-cn)

## 版权与软件许可

ELab 是商业闭源软件。软件的使用以对应发行版提供的许可条款为准。
