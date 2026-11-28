# 恋爱脑清醒日历 / Love-Brain Clarity Calendar

赛道 2：Set It and Forget It。单人（Lavie）。只用测试网。日记正文永远不进链、不上服务器、不进 AI。

Track 2: Set It and Forget It. One person (Lavie). Testnets only. Diary text never goes on-chain, to a server, or to an AI.

## 一句话 / In one sentence

一张软软的月历，安静地见证你把「恋爱脑」念头放下，继续好好生活。

A soft monthly calendar that quietly witnesses you setting a looping romantic thought down and getting on with your life.

## 团（thread）状态机 / Thread state machine

所有关联在一起的日子共享**同一个团状态**，互不牵连其他团。

Days linked together share **one thread state**. Other threads are left alone.

| 状态 / State | 含义 / Meaning |
|---|---|
| 没放下 / Not let go | 默认。新团、或对放下中/已放下的团又写了新的关联条目之后。Default. A new thread, or a letting-go / released thread after a new related write. |
| 放下中 / Letting go | 用户在该团任一天点了「愿意放下」/「我愿意放下啦」，整团一起等待。The user tapped “willing to let go” on any day of the thread, and the whole thread waits together. |
| 已放下 / Released | 放下中且窗口内没有新的关联写入，Reactive 回调后整团释放。Letting-go with no new related write inside the window, then the reactive callback releases the whole thread. |

转移：

Transitions:

1. 没放下 → 点愿意放下 → 放下中。  
   Not let go → tap willing to let go → letting go.
2. 放下中 → 窗口内无新关联写入 → 已放下（demo 约 `CALENDAR_WINDOW=300` 秒；真实生活约 3 天；网页「⏩ 时间快进」只完成放下中的团）。  
   Letting go → no new related write inside the window → released (demo about `CALENDAR_WINDOW=300` seconds; everyday use about 3 days; “⏩ time skip” only finishes threads already letting go).
3. 放下中 → 又写一条关联进本团 → 回到没放下（须再次点愿意放下）。  
   Letting go → a new related write into this thread → back to not let go (pledge again).
4. 已放下 → 又写一条关联进本团 → 回到没放下（团重新打开）。  
   Released → a new related write into this thread → back to not let go (the thread reopens).
5. 全新无关的团从没放下开始；其他团不变。  
   A brand-new unrelated thread starts at not let go. Other threads stay as they are.
6. 「和某天有关」会并入那天所在的**整团**（传递闭包），不只是那一天。  
   “Related to this day” joins the **whole thread** that day belongs to (transitive closure), not only that one day.

只改同一天正文、不新增关联日，**不会**取消放下中。

Editing the text of the same day, without adding a related day, does **not** cancel letting-go.

链上对应：`touch` / `linkAndTouch`（新关联写入）清除 `pledged`+`released`；`pledgeLetGo` 进入放下中；窗口后 `markReleased` 进入已放下。未承诺的团不会被 cron 释放。

On-chain: `touch` / `linkAndTouch` (a new related write) clears `pledged` and `released`; `pledgeLetGo` enters letting-go; `markReleased` after the window enters released. An unpledged thread is not released by cron.

## 三分钟演示脚本 / Three-minute demo script

1. 打开网页（演示模式即可）。右上角可切中文 / English。每次刷新先看开场动画。  
   Open the page (demo mode is enough). The top-right control switches 中文 / English. Each refresh starts with the opening.
2. 写下今天的恋爱脑。文字只留在浏览器 localStorage。  
   Write today’s thought. The text stays in browser localStorage.
3. 若已有往日记录，先答「这次和之前的事有关吗？」：全新一件事，或关联旧心结（可多选 / 从日历选）。连在一起的日子算一团。  
   If older notes exist, answer “is this related to something earlier?”: a new matter, or a link to an old knot (multi-select, or pick from the calendar). Linked days are one thread.
4. 格子上会出现贴纸与虚线；可揭开毒舌神谕大卡（预写语气文案库，不是 AI）。  
   Stickers and dotted lines appear on the cells. You can open the sharp-tongued oracle card (a prewritten tone bank, not an AI).
5. 点「我愿意放下啦」或日历里的「愿意放下」。整团进入**放下中**（链上只记承诺事件，不记日记正文）。  
   Tap “I’m willing to let this go” or “willing to let go” on the calendar. The whole thread enters **letting go** (the chain records only the pledge, not the diary).
6. 若又为同一团写新的关联条目：整团回到**没放下**（链上 touch 清除承诺）；须再次点愿意放下。  
   A new related entry for the same thread returns it to **not let go** (on-chain touch clears the pledge). Tap willing to let go again.
7. 若放下中一直无人再关联写入，窗口结束后 Lasna Reactive 回调 Sepolia，整团变为**已放下**，格子变平静。演示模式可用「⏩ 时间快进」。  
   If letting-go stays quiet, after the window the Lasna reactive contract calls back to Sepolia, the thread becomes **released**, and the cells go calm. Demo mode can use “⏩ time skip.”
8. 无关的新团互不影响。  
   Unrelated new threads do not affect each other.

## 作业要交的三笔交易 / The three transactions to submit

| 种类 / Kind | 链 / Chain | 含义 / Meaning |
|---|---|---|
| 源链 tx / Origin tx | Sepolia | pledge 或 touch / pledge or touch |
| Lasna react tx | Lasna | Reactive 收到事件 / cron 后判断。The reactive contract decides after the event or cron. |
| 目标链回调 tx / Destination callback tx | Sepolia | 标记 thread 已彻底放下。Marks the thread fully released. |

2026-11-28（Asia/Shanghai）已经跑通的三笔哈希写在仓库根目录 [README](../README.md) 里。重新部署时用本机 `starter/script/calendar-lab.ps1` 广播后再替换，不要编造哈希。

The three hashes that completed the loop on 2026-11-28 (Asia/Shanghai) are in the repository [README](../README.md). If you deploy again, replace them only after your own machine broadcasts, and do not invent hashes.

## 隐私与 AI / Privacy and AI

- 日记：仅浏览器。永不 on-chain，永不发往服务器或 AI。  
  Diary: browser only. Never on-chain, never sent to a server or an AI.
- AI：只用于开发辅助。运行时没有 AI，神谕来自预写文案库。  
  AI: development help only. No AI at runtime. The oracle is a prewritten bank of lines.
