# 恋爱脑清醒日历 / Love-Brain Clarity Calendar

一张软软的月历，安静地见证你把「恋爱脑」念头放下，继续好好生活。

日记正文只留在浏览器里。链上只记一团念头有没有被碰过、有没有承诺放下、窗口安静之后有没有被彻底放下。人点一次「我愿意放下啦」之后就可以离开；窗口内如果没有新的关联写入，Lasna 上的 Reactive 会自己请求 Sepolia 回调，把整团标成已放下。

赛道 2：Set It and Forget It。只用测试网。产品说明见 [`docs/product-brief.md`](docs/product-brief.md)。

## 它解决什么问题

恋爱脑的念头常常连成一团：今天的委屈连着上周的那条消息，写一条新的关联，整团又被翻开。人很难守着一个计时器，等「我真的没有再写」这件事自己发生。

这个日历把这件事做成一条不用守着的链：

1. 你在网页里写下念头。正文留在 `localStorage`，不进交易、不上服务器。
2. 连在一起的日子是一团。点「我愿意放下啦」后，整团进入放下中。链上只发出承诺事件。
3. 窗口内如果又写了相关的一条，整团回到没放下，必须重新承诺。
4. 窗口内没有新的关联写入时，Reactive 在 Lasna 上看到 Cron 到期，请求官方 Callback Proxy 回调 Sepolia，整团变成已放下。

演示窗口建议 300 秒。真实生活大约 3 天（259200 秒）。网页演示模式里有「⏩ 时间快进」，只把已经承诺的团当成窗口到期，方便录屏，不会代替链上闭环。

## 架构

同一套日历合约在 Sepolia 上既是事件源，也是回调目的地。Reactive 合约只部署在 Lasna。

| 角色 | 链 | 合约 |
|---|---|---|
| 源（origin） | Ethereum Sepolia `11155111` | `ClarityCalendar`：`openThread` / `touch` / `linkAndTouch` / `merge` / `pledgeLetGo` 发出 `ThreadTouched`、`LetGoPledged`、`ThreadsMerged` |
| Reactive | Lasna `5318007` | `ClarityReactive.react()`：只处理本日历的这三种事件，以及 Lasna Cron100 |
| 目的地（destination） | Ethereum Sepolia | 同一个 `ClarityCalendar.markReleased`，由官方 Callback Proxy 调用，发出 `ThreadReleased` |

窗口用事件里的 Sepolia 时间戳起算，不用区块个数。Cron 用 Lasna 的 `block.timestamp` 判断是否到期。

```
用户钱包 (Sepolia)
  |  pledgeLetGo / touch / linkAndTouch / merge
  v
ClarityCalendar                         Sepolia  0x1aC6500DE229D169F4832BbE24Efdc5b1c720A46
  |  emit LetGoPledged | ThreadTouched | ThreadsMerged
  v
Lasna 系统合约 0x8888…8888
  |  把匹配的日志交给 react()          （只有系统合约能调用 react）
  v
ClarityReactive.react()                 Lasna    0xD7a09ee768fca18d0a8AF3b3fa3FD0b750ff03Ea
  |  pledge：入队，并订阅 Cron100
  |  touch ：出队；旧窗口不能再释放，必须重新 pledge
  |  错误 topic：return，不入队
  |  Cron100 到期且仍 pledged：SYSTEM.requestCallbackV_1_0
  v
官方 Callback Proxy                     Sepolia  0xAa14d9Cd0f788Ca23d11805986C1d8bd035D23b4
  |  把 payload 里的第一个 address 换成 Reactive 地址，再调用目的地
  v
ClarityCalendar.markReleased            Sepolia  （同一个日历合约）
  |  msg.sender 必须是 Proxy；第一个 address 必须是 bindReactive 绑定的 Reactive
  v
emit ThreadReleased                     整团已放下
```

## 安装

需要 [Foundry](https://book.getfoundry.sh/getting-started/installation)（`forge` / `cast`）和 Git。

```bash
git clone --recurse-submodules https://github.com/Chic7777/love-brain-clarity-calendar.git
cd love-brain-clarity-calendar
git submodule update --init --recursive
cd starter
forge test --match-path test/CalendarPath.t.sol --evm-version cancun
```

`starter/lib/reactive-lib-omni` 是子模块，固定在 `3ade0dcf1d27e67e5783ef807e73a1b9e0c0cce8`（v0.1.0）。`forge-std` 已经放在 `starter/lib/forge-std/src`。重映射写在 `starter/foundry.toml`：`@reactive/` 和 `forge-std/`。

## 部署

下面这套合约已经在 2026-11-28 部署并绑定。网页 `app/config.js` 的 `calendarAddress` 指向 Sepolia 日历，不用改就能连已上线的合约。

只有要重新部署时才需要私钥。复制 `starter/.env.example` 为 `starter/.env`，在本机填写测试钱包的 `PRIVATE_KEY`。`.env` 已被 gitignore，不要提交，也不要发给任何人。

在 `starter/` 里用 PowerShell：

```powershell
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage preflight
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage deployCalendar
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage deployReactive
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage bind
powershell -ExecutionPolicy Bypass -File .\script\calendar-lab.ps1 -Stage demoPledge
```

`preflight` 会先跑上面的 Foundry 测试并检查余额，余额不够就停，不会广播。逐步说明、参数和排错表见 [`docs/calendar-deploy.md`](docs/calendar-deploy.md) 与 [`docs/calendar-troubleshoot.md`](docs/calendar-troubleshoot.md)。

对应的 Forge 脚本在 `starter/script/DeployCalendar.s.sol`（`DeployCalendar`、`DeployCalendarReactive`、`BindCalendarOnSepolia`、`BindCalendarOnLasna`、`DemoPledge`、`DemoTouch`、`StopCalendar`）。部署字节码使用 Cancun。

## 运行

网页是静态文件，双击或用浏览器打开 `app/index.html` 即可（`file://`）。不需要本地服务器，也不使用 `fetch` 加载本目录资源。ethers 的 CDN 失败时，演示模式仍然可用。

1. 打开页面，跳过或看完开场。
2. 右上角可切换中文 / English。
3. 「进入演示模式」或「填入示例数据」：日记只写在这台浏览器里。
4. 有钱包时连接 Sepolia（chainId `11155111`），承诺和触碰会发到 `config.js` 里的日历合约。
5. 神谕大卡来自 `app/js/oracle.js` 的预写句子，不是在线模型。

手机宽度优先。宽屏会把页面收成大约 430px 的卡片。

## 怎么验证

本地测试（至少一条成功路径，以及若干不该发生的路径：陌生人不能调用 `markReleased`、窗口未到不释放、`CRON_CAP` 限制每次 Cron 的工作量、错误 topic 被忽略、新的关联写入会取消承诺）：

```bash
cd starter
forge test --match-path test/CalendarPath.t.sol --evm-version cancun
```

Sepolia 回调 gas 对照（不用于部署字节码）：

```bash
forge test --match-path test/CalendarPath.t.sol --evm-version amsterdam --match-test test_markReleased_oneSlotAndUnderStipend
```

链上闭环用下面三笔已经确认的交易核对，不要另编哈希。一次通过的原始测试输出在 [`docs/calendar-forge-test.txt`](docs/calendar-forge-test.txt)。

## 合约地址

| 合约 | 链 | 地址 |
|---|---|---|
| ClarityCalendar | Ethereum Sepolia | [`0x1aC6500DE229D169F4832BbE24Efdc5b1c720A46`](https://sepolia.etherscan.io/address/0x1aC6500DE229D169F4832BbE24Efdc5b1c720A46) |
| ClarityReactive | Lasna | [`0xD7a09ee768fca18d0a8AF3b3fa3FD0b750ff03Ea`](https://lasna.reactscan.net/address/0xD7a09ee768fca18d0a8AF3b3fa3FD0b750ff03Ea) |
| 官方 Callback Proxy | Ethereum Sepolia | [`0xAa14d9Cd0f788Ca23d11805986C1d8bd035D23b4`](https://sepolia.etherscan.io/address/0xAa14d9Cd0f788Ca23d11805986C1d8bd035D23b4) |

Lasna 系统合约（投递 `react()` 的调用方）是 `0x8888888888888888888888888888888888888888`。已部署的 `ClarityReactive` 读出来是 `WINDOW = 300` 秒、`CRON_CAP = 8`，`recipient` 与 `ORIGIN_CONTRACT` 都是上面的日历，Lasna `debt` 为 0。

## 完整闭环交易

2026-11-28（Asia/Shanghai）跑通的三笔，按顺序：

1. 源链（Sepolia pledge，12:58）  
   [`0x5356cd7468f54cf70884cd070b0e49659a27b243f44d61beac99e0b8f268a495`](https://sepolia.etherscan.io/tx/0x5356cd7468f54cf70884cd070b0e49659a27b243f44d61beac99e0b8f268a495)

2. Reactive（Lasna Cron100，请求释放）  
   [`0xbb708ba59ce99f1e604f9203a9c5b6e05f82f157631930df15c6320610a7da68`](https://lasna.reactscan.net/tx/0xbb708ba59ce99f1e604f9203a9c5b6e05f82f157631930df15c6320610a7da68)

3. 目的地（Sepolia `ThreadReleased`，13:09）  
   [`0xc19c15675976f694c1a75e648f5c97075f7619a35cdfc3191dd58765b4a2e623`](https://sepolia.etherscan.io/tx/0xc19c15675976f694c1a75e648f5c97075f7619a35cdfc3191dd58765b4a2e623)

另外一笔不是这三笔作业交易：Lasna 上处理源事件的 `react`  
[`0x4b45a544588129efcce0227b92cfd05eb9c26646adf2b776c1f8ca280a48eca7`](https://lasna.reactscan.net/tx/0x4b45a544588129efcce0227b92cfd05eb9c26646adf2b776c1f8ca280a48eca7)。

## 出问题怎么办

Reactive 合约用 lREACT 付费。lREACT 花完之后，系统合约记下的 `debt` 只要大于 0，网络就不再把事件和 Cron 投递给它，释放会静默停住，看起来像什么都没发生。补救是向 `ClarityReactive` 转入 lREACT，和/或调用它的 `coverDebt()`，把欠款付给 Lasna 系统合约。目的地回调由 `ClarityCalendar` 用 Sepolia ETH 付给 Callback Proxy，失败也会扣这笔 ETH。`markReleased` 若失败（gas 不够、调用者不是 Proxy、或注入的地址不是已绑定的 Reactive），这笔目的地交易失败，日历上的团不会变成已放下；Reactive 在发出回调请求时已经把该团标成 released 并移出队列，所以失败不会自动再请求一次。日历合约的 ETH 不够、或 Proxy 侧 `debt > 0` 时，之后的回调同样停住，需要给日历合约补 ETH 并调用 `coverDebt()`。更多对照见 [`docs/calendar-troubleshoot.md`](docs/calendar-troubleshoot.md)。

三道保护：

1. **只在该触发的时候触发。** 只有 Lasna 系统合约能调用 `react()`，只有 Sepolia Callback Proxy 能调用 `markReleased()`，而且回调里的地址必须是 `bindReactive` 绑定的那个 Reactive。不是本日历、不是 Sepolia、或 topic 对不上的日志会被忽略。窗口还没到不会释放。放下中的团如果又有新的关联写入，承诺被清掉，必须重新 pledge，旧窗口不能把团放掉。
2. **同一件事不做两次。** 已经释放的团，以及已经取消承诺、不在队列里的团，不会再次被释放。`markReleased` 看到未承诺或已经放下的团会直接返回。
3. **上限。** 每次 Cron tick 最多处理 `CRON_CAP` 个团。队列空了会退订 Cron，避免空转扣费。所有者可以调用 `stop()` 停掉事件订阅和 Cron。

## AI

AI 只在开发时帮忙写合约、脚本、网页和文档，运行时没有 AI。神谕是本地静态文案库。验证是 `forge test` 加上上面那条链上闭环。说明见 [`docs/ai-usage.md`](docs/ai-usage.md)。

## 许可

[MIT](LICENSE)。`starter/lib/forge-std` 与 `starter/lib/reactive-lib-omni` 使用它们各自的许可证。
