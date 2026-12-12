# 全游戏存档解锁 · All-Game Save Unlocker

> **一个教程仓库。** 不提供破解补丁，也不提供现成存档。
> 只教一件事：把一个强力的本地 AI Agent 指向你的游戏目录，让它自己去分析存档格式、写脚本、跑完解锁。
>
> *A tutorial repository. No cracks, no pre-made saves — just one idea: point a capable local AI Agent at your game folder and let it work out the save format, write the scripts, and unlock everything itself.*

[![中文](https://img.shields.io/badge/语言-中文-blue)](#中文版--chinese) [![English](https://img.shields.io/badge/lang-English-green)](#english-version)

---

## 中文版 / Chinese

### 目录

| 章节 | 内容 |
| --- | --- |
| [适合谁](#适合谁) | 这套流程能解决什么 |
| [准备工作](#准备工作) | 开工前必须满足的两个前提 |
| [第一步](#第一步下载-dsh) | 下载 DSH |
| [第二步](#第二步申请-api-密钥) | 申请 API 密钥并配置会话 |
| [第三步](#第三步找到游戏根目录) | 找到游戏根目录并复制路径 |
| [第四步](#第四步粘贴地址让-agent-开跑) | 粘贴地址，让 Agent 开跑 |
| [提示词模板](#提示词模板) | 直接复制使用 |
| [常见问题](#常见问题-faq) | 没效果怎么办 |

### 适合谁

- 单机游戏想直接跳到后期内容，不想重复刷。
- **Galgame / 视觉小说**玩家：不想一条条走剧情、刷好感度、挨个解锁 CG。
- 成就党、收集党：懒得满地图找收集品、刷物品数量。
- 存档被自己玩坏了，想回到一个资源齐全的状态。

核心逻辑很简单：**存档就是一个本地文件**（或者一组文件）。只要它是本地文件，本地 Agent 就能读写它；只要它能被读写，里面的数值、标志位、解锁记录就能被改。

---

### 准备工作

只需要两个前提，缺一个都跑不通：

1. **游戏必须已经存在存档文件。**
   游戏装好之后，先进去玩几分钟，随便存一次档，然后退出。
   没有存档文件 = 没有可改的对象，Agent 也无从下手。
2. **你有一个能执行命令的本地 Agent。**
   本教程使用 **DeepSeek Harness（DSH）** 作为示例。它能在你的电脑上直接读写文件、跑脚本、下载工具。

> **PS：** 如果你手上已经有别的本地 Agent 工具（比如豆包的工作模式，能力可能弱一些），可以跳过第一步，直接从 [第三步](#第三步找到游戏根目录) 开始。

---

### 第一步：下载 DSH

打开官网：

**<https://www.deepseek.com/harness/>**

页面往下看，点 **「下载 Windows 版」**：

![DSH 官网下载入口](imag/20261212-194710.png)

下载安装包，安装，然后打开。

---

### 第二步：申请 API 密钥

DSH 首次启动会要求填入 API 密钥。到 DeepSeek 后台自己申请一个：

**<https://platform.deepseek.com/usage>**

拿到密钥（形如 `sk-xxxxxxxx...`）后粘贴进去，进入主界面。

进入主界面后，把会话框调成下面这样 —— **两个地方的设置都很关键**：

![会话框设置：完全权限 + 模型选择](imag/20261212-195837.png)

| 位置 | 要选的值 | 为什么 |
| --- | --- | --- |
| 左侧权限下拉框 | **完全权限** | 否则 Agent 无法在游戏目录里写文件、也无法下载工具 |
| 右侧模型下拉框 | **deepseek-v4.1-flash**（或任意较强模型） | 模型太弱会分析不出存档结构，改了半天没效果 |

> 权限给足是整套流程能跑通的前提。它只能在**你指定的目录**里干活，所以给路径的时候别给整个磁盘根目录。

---

### 第三步：找到游戏根目录

这里拿 **《剑星》（Stellar Blade）** 做示例，其他游戏操作完全一样。

#### 3.1 从 Steam 打开游戏文件夹

在 Steam 库里找到游戏 → **鼠标右键** → **管理** → **浏览本地文件**：

![Steam 右键菜单：管理 → 浏览本地文件](imag/20261212-200259.png)

资源管理器会直接打开到游戏根目录。

#### 3.2 复制这个路径

在资源管理器里，用鼠标**左键点一下**地址栏的空白处（让路径变成可编辑 / 可复制的蓝色选中状态），然后**右键 → 复制**：

![在地址栏点一下，右键复制路径](imag/20261212-200407.png)

复制到的内容大概长这样：

```text
D:\steam\steamapps\common\StellarBlade
```

> 不是 Steam 游戏也没关系（Epic、GOG、绿色版、模拟器都行），只要能找到游戏的安装目录、看到 `.exe` 那一层，就是对的。

---

### 第四步：粘贴地址，让 Agent 开跑

回到 DSH 的会话框，把下面的提示词粘进去，**把最后的路径换成你在第三步复制到的地址**，然后回车发送：

```text
帮我解锁这个游戏的全部存档，剧情，CG，成就，好感度，物品，收集品。
如果需要下载什么工具你直接下载，帮我下载到 D 盘。
游戏在：D:\steam\steamapps\common\StellarBlade
```

发送之后就不用管了，等它自己跑。它通常会做这些事：

1. 遍历游戏目录，判断存档类型（明文 JSON / INI / SQLite / 二进制 / 加密容器 / 云存档）。
2. 找到存档实际所在位置（有时不在游戏目录，而在 `%LOCALAPPDATA%`、`Documents`、Steam `userdata` 下）。
3. 下载需要的工具（十六进制编辑器、解包脚本、SQLite 浏览器等）。
4. 写脚本批量修改数值与解锁标志位。
5. 改完自己做一遍校验，告诉你哪些改动已经生效、哪些没找到对应字段。

> **PS：** 一轮跑完，**大约 90% 的存档内容能直接解锁**。
> 如果发现还有东西没解锁（比如某个 CG、某把武器、某个成就没亮），就在同一个会话里**补一句具体清单**，再让它跑一轮 —— 基本可以做到 100%。

补充说明的写法（越具体越好）：

```text
还差这几个没解锁：
- 全部 CG 的第 12、15、18 号
- 成就「无伤通关」「全收集」
- 武器「血刃」和它的三个强化等级
再检查一遍存档，把它们解锁。
```

> **Galgame / 视觉小说玩家特别适用**：不想一条条走剧情、刷好感度的，这套流程几乎是刚需，强烈推荐。多路线的游戏可以一次性把所有路线、所有 CG、所有结局标记全部点亮。

---

### 提示词模板

通用版，复制后改路径即可：

```text
帮我解锁这个游戏的全部存档，剧情，CG，成就，好感度，物品，收集品。
如果需要下载什么工具你直接下载，帮我下载到 D 盘。
游戏在：<游戏根目录路径>
```

补充轮次：

```text
上一轮还有这些没生效：<具体列出来>
重新检查存档文件，把没解锁的补上。
```

---

### 常见问题 FAQ

| 现象 | 原因 | 处理方式 |
| --- | --- | --- |
| Agent 说找不到存档 | 还没进游戏存过档 | 进游戏玩几分钟，手动存一次档，退出后再跑 |
| 改完进游戏没变化 | 游戏有云存档，覆盖了本地文件 | 先关掉 Steam 云同步，或让 Agent 一起改云存档目录 |
| 路径里带空格报错 | 命令没加引号 | 让 Agent 用引号包住路径，例如 `"D:\My Games\XXX"` |
| 存档是加密 / 二进制 | 需要先解密或按结构体解析 | 直接告诉 Agent「存档是加密的，先分析格式」 |
| 改完游戏崩溃 | 数值越界（比如等级超过上限） | 让 Agent 回滚到备份，改成合法范围内的最大值 |
| 权限不足，写不进去 | 会话框没设成「完全权限」，或文件被杀软锁定 | 改成完全权限，关掉占用存档的进程再跑 |

**动手前先备份**：在游戏目录里把存档文件夹整个复制一份（或者让 Agent 先帮你备份），出问题能一键还原。这一步建议直接写进提示词：

```text
动手之前，先把整个存档目录备份一份，改完告诉我备份在哪里。
```

---

## English Version

### Contents

| Section | What it covers |
| --- | --- |
| [Who this is for](#who-this-is-for) | What this workflow solves |
| [Prerequisites](#prerequisites) | Two hard requirements |
| [Step 1](#step-1-download-dsh) | Download DSH |
| [Step 2](#step-2-get-an-api-key) | Get an API key and configure the session |
| [Step 3](#step-3-locate-the-game-root-folder) | Locate the game root folder and copy its path |
| [Step 4](#step-4-paste-the-path-and-let-the-agent-run) | Paste the path and let the Agent run |
| [Prompt templates](#prompt-templates) | Copy and use |
| [FAQ](#faq) | What to do when it doesn't work |

### Who this is for

- Single-player players who want late-game content without the grind.
- **Visual novel / galgame** players who don't want to replay routes for every CG and affection point.
- Completionists who can't be bothered to hunt down every collectible.
- Anyone whose save got bricked and wants a fully-stocked state back.

The core idea is simple: **a save file is just a local file.** If it's local, a local Agent can read and write it. If it can be read and written, the numbers, flags, and unlock records inside it can be changed.

---

### Prerequisites

Two things, and neither is optional:

1. **The game must already have a save file.**
   After installing, launch the game, play a few minutes, save once, then quit.
   No save file = nothing to modify, and the Agent has nothing to work with.
2. **A local Agent that can execute commands.**
   This guide uses **DeepSeek Harness (DSH)**. It reads and writes files on your machine, runs scripts, and downloads tools directly.

> **Note:** If you already have another local Agent tool (for example Doubao's work mode — likely less capable), you can skip Step 1 and jump straight to [Step 3](#step-3-locate-the-game-root-folder).

---

### Step 1: Download DSH

Open the official site:

**<https://www.deepseek.com/harness/>**

Scroll down and click **"Download for Windows"**:

![DSH download page](imag/20261212-194710.png)

Download, install, and launch it.

---

### Step 2: Get an API key

On first launch DSH asks for an API key. Create one in the DeepSeek console:

**<https://platform.deepseek.com/usage>**

Paste the key (`sk-xxxxxxxx...`) and enter the main UI.

Then configure the chat box exactly like this — **both settings matter**:

![Chat box settings: full permissions + model selection](imag/20261212-195837.png)

| Where | What to pick | Why |
| --- | --- | --- |
| Permission dropdown (left) | **Full permissions** (`完全权限`) | Otherwise the Agent can't write into the game folder or download tools |
| Model dropdown (right) | **deepseek-v4.1-flash** (or any stronger model) | A weaker model won't figure out the save structure — you'll get no visible change |

> Full permissions are what makes the whole flow work. The Agent still only touches the folder you give it, so never hand it a drive root.

---

### Step 3: Locate the game root folder

The example uses **Stellar Blade**; every other game works the same way.

#### 3.1 Open the game folder from Steam

In your Steam library, **right-click** the game → **Manage** → **Browse local files**:

![Steam context menu: Manage → Browse local files](imag/20261212-200259.png)

Explorer opens directly in the game root folder.

#### 3.2 Copy that path

**Left-click once** on the address bar (so the path becomes editable/selected), then **right-click → Copy**:

![Click the address bar, right-click to copy the path](imag/20261212-200407.png)

You'll get something like:

```text
D:\steam\steamapps\common\StellarBlade
```

> Not a Steam game? No problem — Epic, GOG, portable builds, and emulators all work. As long as you can reach the install folder with the game `.exe` in it, you have the right path.

---

### Step 4: Paste the path and let the Agent run

Back in the DSH chat box, paste the prompt below, **replace the path with the one you copied in Step 3**, and press Enter:

```text
Unlock all saves, story, CG, achievements, affection levels, items and
collectibles for this game. Download any tools you need — put them on D:.
The game is at: D:\steam\steamapps\common\StellarBlade
```

(Chinese prompt works equally well and is what the screenshots show:)

```text
帮我解锁这个游戏的全部存档，剧情，CG，成就，好感度，物品，收集品。
如果需要下载什么工具你直接下载，帮我下载到 D 盘。
游戏在：D:\steam\steamapps\common\StellarBlade
```

Then step away. A typical run does this:

1. Walks the game folder and identifies the save format (plain JSON / INI / SQLite / binary / encrypted container / cloud save).
2. Finds where the save actually lives — often *not* in the game folder but under `%LOCALAPPDATA%`, `Documents`, or Steam `userdata`.
3. Downloads whatever it needs (hex editor, unpackers, SQLite browser, etc.).
4. Writes scripts to batch-modify values and unlock flags.
5. Verifies its own work and reports what changed and what it couldn't find.

> **Note:** One pass typically unlocks **about 90%** of the content.
> If something is still locked (a CG, a weapon, an achievement), **list it specifically** in the same session and run another pass — that usually closes the gap to 100%.

Follow-up example:

```text
These are still locked:
- CG entries 12, 15 and 18
- Achievements "no-damage clear" and "all collectibles"
- Weapon "Blood Edge" and its three upgrade tiers
Re-check the save and unlock them.
```

> **Especially good for galgame / visual novel players** who don't want to replay routes for affection points. Multi-route games can have every route, CG and ending flagged in a single run.

---

### Prompt templates

General purpose — copy and swap the path:

```text
Unlock all saves, story, CG, achievements, affection, items and collectibles.
Download any tools you need to D:.
The game is at: <GAME_ROOT_PATH>
```

Follow-up pass:

```text
Last pass didn't apply these: <list them>
Re-check the save files and unlock whatever is still missing.
```

---

### FAQ

| Symptom | Cause | Fix |
| --- | --- | --- |
| Agent can't find a save | You never saved in-game | Launch the game, play a bit, save manually, quit, then rerun |
| Nothing changed in-game | Cloud saves overwrote your local file | Disable Steam Cloud sync first, or have the Agent patch the cloud save dir too |
| Errors on paths with spaces | Command not quoted | Have the Agent wrap the path: `"D:\My Games\XXX"` |
| Save is encrypted / binary | Needs decryption or struct parsing | Tell it plainly: "the save is encrypted, analyze the format first" |
| Game crashes after edits | Out-of-range values (e.g. level above cap) | Restore the backup and clamp to the max legal value |
| Permission denied on write | Not set to Full permissions, or the file is locked | Switch to Full permissions, close whatever holds the save open |

**Back up first.** Copy the whole save folder (or just tell the Agent to do it) before any edits, so a bad run is one restore away. Best added to the prompt itself:

```text
Before changing anything, back up the entire save folder and tell me where the backup is.
```
