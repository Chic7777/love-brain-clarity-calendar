# 恋爱脑清醒日历：本地部署指南 / Local deploy guide

本仓库：<https://github.com/Chic7777/love-brain-clarity-calendar>。下面的命令都从仓库里的 `starter/` 目录执行。

This repository: <https://github.com/Chic7777/love-brain-clarity-calendar>. Run the commands below from `starter/`.

只使用测试网。**不要把私钥发给任何人，也不要提交 `starter/.env`。** 本仓库脚本和文档不会读取或打印私钥。AI 只参与开发，运行时没有 AI。

Testnets only. **Do not send the private key to anyone, and do not commit `starter/.env`.** Scripts and docs in this repo do not read or print the key. AI helped during development only. There is no AI at runtime.

产品说明与三分钟演示稿：[`product-brief.md`](product-brief.md)。

Product brief and the three-minute demo script: [`product-brief.md`](product-brief.md).

## 你要跑通的三笔交易 / The three transactions to complete

| 顺序 / Order | 种类 / Kind | 链 / Chain | 你怎么得到 / How you get it |
|---|---|---|---|
| 1 | 源链 tx / Origin tx | Sepolia | `demoPledge` 或网页里 pledge/touch。`demoPledge`, or pledge/touch in the page. |
| 2 | Lasna react tx | Lasna | Reactive 自动响应事件 / Cron；用 Reactscan 查合约。The reactive contract answers the event or Cron on its own; look up the contract on Reactscan. |
| 3 | 目标链回调 tx / Destination callback tx | Sepolia | 窗口过后出现 `ThreadReleased`；用 Etherscan 查日历合约。After the window, `ThreadReleased` shows up; look up the calendar on Etherscan. |

已验证的三笔哈希在仓库根目录 [README](../README.md)。若你重新部署，等本机广播成功后再替换 README 里的哈希，**不要提前编造**。

The three verified hashes are in the repository [README](../README.md). If you deploy again, replace those hashes only after a broadcast from your machine succeeds. **Do not invent them ahead of time.**

## 部署前准备 / Before you deploy

1. 安装 Foundry，确认 `forge` / `cast` 可用。  
   Install Foundry and confirm `forge` / `cast` run.
2. 打开 `starter/.env`（已 gitignore）。确认有 `PRIVATE_KEY=`（测试钱包）。本项目**只需要一个钱包**。  
   Open `starter/.env` (gitignored). It needs `PRIVATE_KEY=` for a test wallet. This project **needs only one wallet**.
3. 确认有：  
   Also confirm:
   - `SEPOLIA_RPC_URL`、`LASNA_RPC_URL`
   - `CALLBACK_PROXY=0xAa14d9Cd0f788Ca23d11805986C1d8bd035D23b4`
   - `ORIGIN_CHAIN_ID=11155111`、`DEST_CHAIN_ID=11155111`
4. 可选日历参数（脚本会写入缺省值）：  
   Optional calendar settings (the script writes defaults if they are missing):
   - `CALENDAR_WINDOW=300`（**录 demo 建议 300 秒 = 5 分钟**，方便等完整释放；正式/真实生活约 3 天 = `259200`。合约允许任意正秒数，只要不是 0）  
     **300 seconds (5 minutes) is the suggestion for a demo recording**, so the full release is easy to wait for. Everyday use is about 3 days = `259200`. Any positive number of seconds is allowed, as long as it is not 0.
   - `CALENDAR_CRON_CAP=8`
   - `CALENDAR_FUND=1000000000000000`（0.001 ETH，付回调 gas / 0.001 ETH, pays callback gas）
   - `CALENDAR_REACTIVE_FUND=50000000000000000`（0.05 lREACT）

金额请写成 **wei 整数**，或 `0.001 ether` 这种形式；不要写裸小数，否则 Foundry 可能丢掉整份 `.env`。

Write amounts as **wei integers**, or as `0.001 ether`. Do not write a bare decimal, or Foundry may drop the whole `.env`.

## 一步一步 / Step by step (PowerShell)

在 `starter` 目录：

From the `starter` directory:

```powershell
cd starter

powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage preflight
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage deployCalendar
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage deployReactive
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage bind
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage demoPledge
# 等 CALENDAR_WINDOW 秒之后（录 demo 建议 300；网页演示模式也可用「⏩ 时间快进」）
# Wait CALENDAR_WINDOW seconds (300 for a demo recording; the page demo can also use “⏩ time skip”)
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage verify
# 或 / or
powershell -ExecutionPolicy Bypass -File .\script\verify-calendar.ps1
```

`preflight` 会跑 `forge test --match-path test/CalendarPath.t.sol --evm-version cancun`，并检查余额；**余额不够会停住，不会广播**。

`preflight` runs `forge test --match-path test/CalendarPath.t.sol --evm-version cancun` and checks balances. **If the balance is short it stops and does not broadcast.**

当前网页已经指向已部署的 Sepolia 日历：`app/config.js` 的 `calendarAddress` 是 `0x1aC6500DE229D169F4832BbE24Efdc5b1c720A46`。只有重新部署时，才把新的 `CALENDAR_ADDR` 抄进去。

The page already points at the deployed Sepolia calendar: `calendarAddress` in `app/config.js` is `0x1aC6500DE229D169F4832BbE24Efdc5b1c720A46`. Copy a new `CALENDAR_ADDR` in only if you deploy again.

网页可直接双击 `app/index.html`（`file://`）预览：页面默认是演示模式，会显示「演示中」徽章；也可「填入示例数据」，写日记层会打开。演示模式里有不显眼的「⏩ 时间快进」，把已承诺的团当作窗口到期变平静（录屏不必真等 300 秒）。不依赖 `fetch`。ethers 从本地 `app/vendor/ethers.umd.min.js` 加载，这份脚本失败也不影响演示。手机宽度优先；电脑上会居中成约 430px 卡片。

Open `app/index.html` directly (`file://`) to preview. The page starts in demo mode and shows the “demo” badge; “fill sample data” opens the writing layer. Demo mode has a quiet “⏩ time skip” that treats an already pledged thread as if the window expired (a recording does not have to wait the real 300 seconds). Local files are not loaded with `fetch`. ethers loads from the local file `app/vendor/ethers.umd.min.js`, and a failed load of that script does not block the demo. The layout is phone-first; on a desktop it centers as a card about 430px wide.

## 链上在记什么 / What the chain records

- **会记**：thread 的 touch、放下承诺（事件含义：我愿意好好生活）、合并、彻底放下。  
  **Recorded:** a thread touch, the let-go pledge (the event means “I will live well”), a merge, and the full release.
- **不记**：日记正文、姓名、聊天记录。正文只在浏览器 `localStorage`。  
  **Not recorded:** diary text, names, chat logs. The text stays in browser `localStorage`.

用户 touch / 新的关联写入会把整团打回「没放下」（清除 pledged 与 released）。只有再次 `pledgeLetGo` 才进入「放下中」；窗口内无新关联写入才「已放下」。未承诺的团不会被 cron 释放。

A user touch / new related write returns the whole thread to “not let go” (clears pledged and released). Only another `pledgeLetGo` enters “letting go.” “Released” happens only when the window has no new related write. Cron does not release an unpledged thread.

## 和训练营其他练习的关系 / Other camp exercises

这个产品仓库只包含恋爱脑清醒日历。`signal` / `spread` / `d5` / 官方 `Camp*` 合约不在这里。部署脚本仍会拒绝一份已知的旧地址清单；如果你的 `.env` 里还留着 `SIGNAL_*`、`SPREAD_*`、`D5_*` 或 `ORIGIN_ADDR` / `REACTIVE_ADDR` / `CALLBACK_ADDR`，脚本也不会把那些地址当成 `CALENDAR_*` 使用。

This product repository contains only the Love-Brain Clarity Calendar. The `signal` / `spread` / `d5` / official `Camp*` contracts are not here. The deploy script still refuses a known list of old addresses. If your `.env` still has `SIGNAL_*`, `SPREAD_*`, `D5_*`, or `ORIGIN_ADDR` / `REACTIVE_ADDR` / `CALLBACK_ADDR`, the script will not treat those addresses as `CALENDAR_*`.

## 本地测试 / Local tests

```bash
cd starter
forge test --match-path test/CalendarPath.t.sol --evm-version cancun -vv
forge test --match-path test/CalendarPath.t.sol --evm-version amsterdam --match-test test_markReleased_oneSlotAndUnderStipend -vv
```

Amsterdam 只用来对照 Sepolia 回调 gas；**部署字节码用 cancun**。

Amsterdam is only for comparing Sepolia callback gas. **Deployed bytecode uses Cancun.**
