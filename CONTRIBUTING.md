# 参与贡献

感谢你帮助这份指南保持准确！🙌

## 报告变化

请开一个 issue，包含：
- 成就或高亮标识的名称
- 变化内容（新徽章、新阈值、触发条件不同）
- **证据**：主页链接、截图，或 GitHub changelog / 文档链接

## 编辑指南

1. Fork 仓库并新建分支。
2. 在 [`data/achievements.json`](data/achievements.json) 中更新阈值或名称。
3. 重新生成素材，并确认所有徽章 URL 仍然可用：
   ```bash
   python scripts/generate_badges.py
   ```
4. 更新 [`achievements/`](achievements) 中对应的页面以及 [`README.md`](README.md) 中的表格。
5. 提交拉取请求。

## 风格

- 步骤保持简短、实用。
- 任何未经确认的内容都要标注为**未确认**。
- 链接 GitHub 官方徽章图片时使用 `github.githubassets.com`，不要把图片副本提交到仓库。
