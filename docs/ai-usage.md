# AI 使用说明

- **开发**：合约、脚本、网页和文档在编写时使用了 AI 辅助，并经人工审阅与本地 Foundry 测试。
- **运行时**：没有 AI。神谕来自 `app/js/oracle.js` 预写文案库，用本地关键词匹配分类。日记正文不离开浏览器，不发送到任何服务器或模型。
- **赛道**：因此选择赛道 2（Set It and Forget It），而不是依赖运行时 AI 的赛道 3。
- **验证**：本地 `forge test --match-path test/CalendarPath.t.sol --evm-version cancun`，加上 2026-11-28 已在测试网完成的源链 → Lasna → 目标链闭环（哈希见仓库 README）。神谕句子是 `app/js/oracle.js` 里的静态文案库。
