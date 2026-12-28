# AI Roundtable · AI 圆桌

[简体中文](README.md) · **English**　|　Windows 10 / 11 · x64 · v0.3.0

> **A note from the author** (translated from Chinese) · [1228934866@qq.com](mailto:1228934866@qq.com)
>
> If you have any questions, email me. All the features are implemented, so you can [download the app and try it yourself](https://github.com/BIG636/ai-roundtable/releases/download/v0.3.0/AI-Roundtable-Setup-0.3.0-x64.exe). I'll update it when I think of features I want to add or find issues to fix. AI wrote the rest of this description. I haven't read it.

**Bring Codex, your Kimi web subscription and OpenAI-compatible models into one conversation.** Ask one participant for a plan, another to challenge it and a third to check the result. Step in at any point and the next speaker picks up where you left off.

**[Download for Windows x64](https://github.com/BIG636/ai-roundtable/releases/download/v0.3.0/AI-Roundtable-Setup-0.3.0-x64.exe)** · [Release notes](https://github.com/BIG636/ai-roundtable/releases/tag/v0.3.0) · [SHA-256 checksum](https://github.com/BIG636/ai-roundtable/releases/download/v0.3.0/AI-Roundtable-Setup-0.3.0-x64.exe.sha256)

## Three ways to connect, five seats at the table

| Seats | Connection | What you can do |
| --- | --- | --- |
| **Kimi on the web** | The included Edge extension connects to your signed-in Kimi conversation. It uses your existing web plan and quota. **No separate Kimi API key is required.** | Bring Kimi's replies into the shared transcript. |
| **Codex A and B** | Sign in once with your ChatGPT account. Each seat keeps its own session. | Choose a model and reasoning effort for each seat to review the same problem from different angles. |
| **API A and B** | Set an OpenAI-compatible endpoint, model ID and key for each seat independently. | Add your own model providers and choose which ones speak in each round. |

## Watch a discussion change course

A shop owner wants to identify orders awaiting shipment. One participant proposes matching order IDs. Another spots a risk of shipping twice when an ID is missing. The owner interrupts to say that order data must stay on the store computer. The participants revise the plan to run locally and agree on a test.

<p align="center"><img src="roundtable-demo.gif" width="600" alt="A new constraint pauses the discussion. The participants resume, revise their plan and finish the round."></p>

*Recorded in the app with sample orders and simulated replies.* [Full conversation](discussion.png) · [Goal and stopping conditions](goal.png)

## Start a round

The app uses Simplified Chinese. The controls below match the labels on screen.

1. Install the Windows build and open **AI 圆桌**. The setup guide lets you choose which participants to connect. Node.js and the Codex runtime are included.
2. For Kimi, sign in on Edge and follow the setup guide to load the bundled `extension` folder. Click **连接当前 Kimi 页** (connect this Kimi tab), complete the connection test and leave the tab open. For an API seat, open **API 接入** (API settings).
3. Send a question, select your connected participants and click **各说一轮** (one round). You can also call on a specific speaker.

Try this with two participants.

> We have eight order rows. Three have shipped, four are pending, and one has no order ID. Have the first participant propose a reconciliation workflow and the second look for ways we could ship the same order twice. Finish with a checklist we can test.

## Control the discussion

- **Choose the sequence.** Use **自动讨论** to set the speaking order and run a fixed number of rounds or work toward a goal.
- **Intervene mid-round.** Send a message to pause the run. Completed turns stay in the transcript. Choose **继续自动讨论** to resume with your new context.
- **Define what counts as done.** Pick a reviewer to check the criteria after each round. It can cite earlier messages to support completion, recommend another round or ask for your input. You can also cap the number of rounds and the run time.
- **Bring in reference material.** Attach images, TXT or Markdown files for Codex and API seats. Use **同步控制** to manage how much context each participant receives next.
- **Return to previous work.** Open **历史讨论** to revisit a conversation. Choose **导出** for a readable Markdown transcript or a structured JSON record.

The app stores transcripts on your computer and sends relevant context to the online providers you select. Leave the computer awake and the local service running to continue a discussion in the background.

[All releases](https://github.com/BIG636/ai-roundtable/releases) · [Issues and suggestions](https://github.com/BIG636/ai-roundtable/issues)
