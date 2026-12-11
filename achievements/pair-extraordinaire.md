<div align="center">

<img src="https://github.githubassets.com/images/modules/profile/achievements/pair-extraordinaire-default.png" width="140" alt="Pair Extraordinaire">

# Pair Extraordinaire

*在已合并的拉取请求中带有共同作者的提交。*

<table><tr><td align="center"><img src="https://github.githubassets.com/images/modules/profile/achievements/pair-extraordinaire-default.png" width="120" alt="Pair Extraordinaire Default"><br><b>默认</b><br><sub>1</sub></td><td align="center"><img src="https://github.githubassets.com/images/modules/profile/achievements/pair-extraordinaire-bronze.png" width="120" alt="Pair Extraordinaire Bronze"><br><b>铜</b><br><sub>10</sub></td><td align="center"><img src="https://github.githubassets.com/images/modules/profile/achievements/pair-extraordinaire-silver.png" width="120" alt="Pair Extraordinaire Silver"><br><b>银</b><br><sub>24</sub></td><td align="center"><img src="https://github.githubassets.com/images/modules/profile/achievements/pair-extraordinaire-gold.png" width="120" alt="Pair Extraordinaire Gold"><br><b>金</b><br><sub>48</sub></td></tr></table>

</div>

| | |
|---|---|
| **状态** | ✅ 已上线 |
| **等级** | 默认 1 · 🥉 铜 10 · 🥈 银 24 · 🥇 金 48 |
| **计入条件** | 包含带 `Co-authored-by:` 标记提交的已合并 PR |
| **难度** | ⭐ 容易 |

## 规则

GitHub 会读取提交信息里的 `Co-authored-by:` 标记。当包含这类提交的拉取请求被合并时，**提交里出现的每个人**（作者和每位共同作者）都会获得一次计数。

| 等级 | 含共同作者提交的已合并 PR | 标记 |
|---|:-:|:-:|
| 默认 | 1 | – |
| 铜 | 10 | `x2` |
| 银 | 24 | `x3` |
| 金 | 48 | `x4` |

## 如何获得

### 1. 拿到搭档的提交邮箱

使用对方 GitHub 账号关联的邮箱。注重隐私的 *noreply* 地址最稳妥：

```
ID+username@users.noreply.github.com
```

可以用 `gh api users/<username> --jq .id` 查任意用户的 ID。

### 2. 加上共同作者标记

在提交正文后留**一个空行**，然后每位共同作者一行：

```bash
git commit -m "Add search feature" -m "Co-authored-by: Jane Doe <12345+janedoe@users.noreply.github.com>"
```

或者在编辑器里：

```
Add search feature

Co-authored-by: Jane Doe <12345+janedoe@users.noreply.github.com>
Co-authored-by: Sam Lee <67890+samlee@users.noreply.github.com>
```

### 3. 开 PR 并合并

合并之后，你们双方都会获得计数。

## 说明

- 在 GitHub 上 **squash 合并**一个包含多位作者提交的 PR 时，GitHub 会自动补上 `Co-authored-by` 标记。
- VS Code Live Share、GitHub Desktop 和许多 IDE 都有“共同作者”字段，可以自动写入标记。
- 邮箱必须匹配共同作者账号上已验证的邮箱，否则提交不会关联到对方。
