# AI 圆桌 · AI Roundtable

**简体中文** · [English](README.en.md)　|　Windows 10 / 11 · x64 · v0.3.0

> **作者本人声明**　·　[1228934866@qq.com](mailto:1228934866@qq.com)
>
> 有问题可以联系我。软件功能都已经实现了，自己[下载试用](https://github.com/BIG636/ai-roundtable/releases/download/v0.3.0/AI-Roundtable-Setup-0.3.0-x64.exe)即可。我发现想做的新功能或者问题会更新。剩下内容介绍都是 AI 写的，我没看。

**把 Codex、已登录的 Kimi 网页版和 API 模型请到同一张桌上。** 让一个模型提方案，另一个找漏洞，再让第三个按你的要求检查结果。你随时可以插话，所有成员接着同一份讨论记录往下说。

*Bring Codex, your Kimi web subscription and OpenAI-compatible models into one discussion on Windows. [Read the English guide →](README.en.md)*

**[下载 Windows x64 安装包](https://github.com/BIG636/ai-roundtable/releases/download/v0.3.0/AI-Roundtable-Setup-0.3.0-x64.exe)**　·　[发行说明](https://github.com/BIG636/ai-roundtable/releases/tag/v0.3.0)　·　[SHA-256 校验文件](https://github.com/BIG636/ai-roundtable/releases/download/v0.3.0/AI-Roundtable-Setup-0.3.0-x64.exe.sha256)

## 三种接入方式，五个席位

| 席位 | 怎样接入 | 可以怎么用 |
| --- | --- | --- |
| **Kimi 网页版** | 通过随附的 Edge 扩展连接已登录的 Kimi 会话，沿用当前账号的网页端订阅权益与额度，**无需另填 Kimi API Key**。 | 直接让 Kimi 参加讨论，回复回到同一份记录里。 |
| **Codex A、B** | 用自己的 ChatGPT 账号登录一次，两个席位各自保留会话。 | 分别选择模型和推理强度，让两位成员从不同角度评审同一问题。 |
| **API A、B** | 为各席位单独填写 OpenAI 兼容接口地址、模型 ID 和密钥。 | 把自己的模型服务加入讨论，按需切换参与者。 |

## 一场讨论是怎样进行的

小店想找出还没发货的订单。第一位成员提议按订单号匹配，第二位指出空号会造成重复发货。店主中途补充“订单数据不能上传服务器”，两位成员随即把方案调整为本机核对，并给出验收清单。

<p align="center"><img src="roundtable-demo.gif" width="600" alt="AI 圆桌操作演示。用户插话后讨论暂停，继续后成员按新条件修改方案，最后导出记录。"></p>

*录屏采用示例订单和模拟回复。*　[查看完整讨论](discussion.png) · [查看目标与停止条件](goal.png)

## 开始第一轮

1. 安装后打开桌面的 **AI 圆桌**，按首次使用向导连接你要用的成员。安装包已带 Node.js 和 Codex 运行组件。
2. 使用 Kimi 时，在 Edge 登录 Kimi，按向导加载安装目录里的 `extension` 文件夹。打开连接器，点 **连接当前 Kimi 页**，完成连接测试并保持该页打开。
3. 发送问题，勾选已连接的成员，点击 **各说一轮**。也可以直接点名，让某一位先回答。

可以用这组数据试一轮。

> 8 行订单里有 3 行已发货、4 行待发货、1 行没有订单号。请第一位成员设计核对流程，第二位成员找出可能重复发货的情况。最后给我一份可以逐项检查的验收清单。

## 让讨论按你的节奏推进

- **安排发言**　选择成员和顺序，跑指定轮数，或设定目标与完成标准。
- **随时插话**　补充信息时自动暂停，保留已完成的发言。点击 **继续自动讨论** 后，下一位成员会看到新条件。
- **检查结果**　指定一位成员在每轮结束后核对目标。它可以引用讨论记录说明完成情况、建议继续，或请你补充信息。你也可以设置轮数和时间上限。
- **带上资料**　给 Codex 和 API 席位附上图片、TXT 或 Markdown 文件。用 **同步控制** 决定下一轮如何补齐上下文。
- **接着上次聊**　从 **历史讨论** 恢复话题，导出 Markdown 阅读，或保留 JSON 结构化记录。

讨论记录保存在本机。调用在线模型时，圆桌会把相关上下文发送给所选服务。保持电脑唤醒、本机服务运行，自动讨论就能在后台继续。

[查看所有版本](https://github.com/BIG636/ai-roundtable/releases)　·　[反馈问题或建议](https://github.com/BIG636/ai-roundtable/issues)
