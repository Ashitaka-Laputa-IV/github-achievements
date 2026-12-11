# 📋 成就进度清单

把它复制到自己的笔记、issue 或个人主页 README 里，边做边勾。
在 `https://github.com/<你的用户名>?tab=achievements` 查看当前徽章。

## 可获取

### <img src="https://github.githubassets.com/images/modules/profile/achievements/starstruck-default.png" width="22"> Starstruck
- [ ] 默认：一个仓库获得 16 颗星
- [ ] 🥉 铜：128 颗星
- [ ] 🥈 银：512 颗星
- [ ] 🥇 金：4,096 颗星

### <img src="https://github.githubassets.com/images/modules/profile/achievements/pull-shark-default.png" width="22"> Pull Shark
- [ ] 默认：2 个已合并 PR
- [ ] 🥉 铜：16 个已合并 PR
- [ ] 🥈 银：128 个已合并 PR
- [ ] 🥇 金：1,024 个已合并 PR

### <img src="https://github.githubassets.com/images/modules/profile/achievements/pair-extraordinaire-default.png" width="22"> Pair Extraordinaire
- [ ] 默认：1 个包含共同作者提交的已合并 PR
- [ ] 🥉 铜：10
- [ ] 🥈 银：24
- [ ] 🥇 金：48

### <img src="https://github.githubassets.com/images/modules/profile/achievements/galaxy-brain-default.png" width="22"> Galaxy Brain
- [ ] 默认：2 个被采纳的回答
- [ ] 🥉 铜：8
- [ ] 🥈 银：16
- [ ] 🥇 金：32

### 单等级
- [ ] <img src="https://github.githubassets.com/images/modules/profile/achievements/quickdraw-default.png" width="22"> Quickdraw：在 5 分钟内关闭 issue 或 PR
- [ ] <img src="https://github.githubassets.com/images/modules/profile/achievements/yolo-default.png" width="22"> YOLO：合并没有经过审查的 PR
- [ ] <img src="https://github.githubassets.com/images/modules/profile/achievements/public-sponsor-default.png" width="22"> Public Sponsor：公开赞助一位开发者

## 主页高亮
- [ ] PRO
- [ ] Developer Program Member
- [ ] Security Bug Bounty Hunter
- [ ] Security Advisory Credit
- [ ] GitHub Campus Expert
- [ ] GitHub Star

**目前可获得总数：** 7 枚成就 · 19 个成就等级（4 × 4 个分级 + 3 个单级） · 6 个可获得的主页高亮

## 在终端查看进度

```bash
# 你发起的已合并 PR 数（Pull Shark）
gh search prs --author @me --merged --limit 1000 --json url --jq length

# 你星标最多的仓库（Starstruck）
gh repo list --limit 200 --json name,stargazerCount --jq 'max_by(.stargazerCount) | "\(.name): \(.stargazerCount) ★"'
```

[← 返回 README](README.md)
