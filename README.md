# Trending

GitHub 趋势日报仓库，由 DSH 的 [dsh-github-trending](https://github.com/morehao/dsh-github-trending) 插件自动生成。

- `trending/` 目录存放日/周/月三档趋势摘要（Markdown）
- 每天 08:30（Asia/Shanghai）自动跑一次，提交到 `trending/<日期>` 分支并自动合并 PR
- 生成模型：`wang/lxj`（openai-compatible 代理模式）
