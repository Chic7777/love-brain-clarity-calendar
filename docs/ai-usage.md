# AI 使用说明 / How AI was used

- **开发 / Development：** 合约、脚本、网页和文档在编写时使用了 AI 辅助，并经人工审阅与本地 Foundry 测试。  
  The contracts, scripts, page, and docs were written with AI assistance, then reviewed by a person and checked with local Foundry tests.
- **运行时 / Runtime：** 没有 AI。神谕来自 `app/js/oracle.js` 预写文案库，用本地关键词匹配分类。日记正文不离开浏览器，不发送到任何服务器或模型。  
  There is no AI. The oracle comes from the prewritten lines in `app/js/oracle.js` and is classified by local keyword matching. Diary text does not leave the browser and is not sent to any server or model.
- **赛道 / Track：** 因此选择赛道 2（Set It and Forget It），而不是依赖运行时 AI 的赛道 3。  
  That is why this is track 2 (Set It and Forget It), rather than track 3, which depends on an AI at runtime.
- **验证 / Verification：** 本地 `forge test --match-path test/CalendarPath.t.sol --evm-version cancun`，加上 2026-11-28 已在测试网完成的源链 → Lasna → 目标链闭环（哈希见仓库 README）。神谕句子是 `app/js/oracle.js` 里的静态文案库。  
  Local `forge test --match-path test/CalendarPath.t.sol --evm-version cancun`, plus the origin → Lasna → destination loop completed on testnet on 2026-11-28 (hashes in the repository README). The oracle lines are the static bank in `app/js/oracle.js`.
