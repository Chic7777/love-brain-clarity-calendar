# 恋爱脑清醒日历 · Foundry

合约、测试和部署脚本。产品说明、已部署地址和三笔闭环交易在仓库根目录 [README](../README.md)。

```bash
git submodule update --init --recursive
forge test --match-path test/CalendarPath.t.sol --evm-version cancun
```

重新部署用 `script/calendar-lab.ps1`（见 [docs/calendar-deploy.md](../docs/calendar-deploy.md)）。私钥只放在本地 `starter/.env`，该文件已被 gitignore。
