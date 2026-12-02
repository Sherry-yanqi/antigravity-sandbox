# antigravity-sandbox

这是个人 OS 的 **Antigravity / 编码溢出试点沙盒**，只用于在隔离仓库里试验远程代理开分支、提交和发起 Pull Request。

## 边界

- 不存放任何密钥、Token、私人账单或投资业务数据。
- 不挂载私有投资仓库，也不把本仓库接到生产系统、驾驶舱或投研数据源。
- 不安装 Muse 或其他具有仓库写入权限的 GitHub App / 连接器。
- 合入 `main` 必须经过 Pull Request；禁止直推、强推或删除 `main`。

本仓库不是生产环境。

## 代理入口

- 行为约束见 [AGENTS.md](AGENTS.md)。
- 首个试点任务见 [docs/pilot-task-01.md](docs/pilot-task-01.md)。
