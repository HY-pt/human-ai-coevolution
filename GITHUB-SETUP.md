# GitHub 仓库创建与初始化说明

**项目：Human-AI Coevolution**  
**作者署名：HY-pt（酒心）**  
**目标账号：HY-pt**  
**目标仓库：`human-ai-coevolution`**  
**目标地址：<https://github.com/HY-pt/human-ai-coevolution>**  
**可见性：Public**  
**版本：V0.1 初始研究材料**

本文档供拥有 GitHub 仓库管理权限的 Agent 使用。请按步骤执行，并在完成后验证结果。

## 1. 创建前检查

1. 确认当前登录账号是 `HY-pt`。
2. 检查 `HY-pt/human-ai-coevolution` 是否已经存在。
3. 如果仓库已经存在：
   - 不要覆盖或删除现有内容；
   - 检查是否为本项目；
   - 若内容不一致，先报告差异并等待确认。
4. 如果仓库不存在，继续创建。

## 2. 仓库设置

| 设置项 | 值 |
|---|---|
| Repository name | `human-ai-coevolution` |
| Owner | `HY-pt` |
| Visibility | Public |
| Description | `Open research notes on human-AI coevolution, dynamic AGI, data regenerative resilience, and composite intelligence.` |
| Website | 留空 |
| Initialize with README | No（由本文件包提供） |
| .gitignore template | None |
| License template | None（作者尚未决定授权协议） |
| Default branch | `main` |

建议 Topics：
- `human-ai-coevolution`
- `artificial-intelligence`
- `agi`
- `human-ai-collaboration`
- `open-research`
- `agent-systems`

不要擅自添加作者邮箱、真实姓名、机构、所在地或其他个人信息。

## 3. 上传初始文件

将本压缩包内的 `human-ai-coevolution/` 目录下全部文件和子目录上传到仓库根目录，保持目录结构不变。

应包含：
- `README.md`
- `AGENTS.md`
- `CITATION.cff`
- `hypotheses/`
- `research-notes/`
- `research/`
- `experiments/`

注意：
- `GITHUB-SETUP.md` 是给执行建仓任务的 Agent 阅读的操作说明，可一并保留在仓库根目录，也可以在初始化完成后移入 `research-notes/` 或删除；推荐保留，方便后续协作者了解项目设置。
- 不要改写作者的署名格式：`HY-pt（酒心）`。
- 不要把探索性假说写成已证实结论。
- 不要编造论文、数据、实验结果或引用。
- 不要添加未经作者确认的 License。
- 不要启用不必要的 Actions、自动发布或第三方应用。

## 4. 建议的首个 Commit

Commit message：

`Initialize open research notes on human-AI coevolution`

Commit body（可选）：

`Add initial hypotheses, research notes, open questions, literature leads, and contribution guidance. All hypotheses are explicitly marked as exploratory and unverified.`

## 5. 完成后验证

请检查并报告：

1. 仓库 URL 是否为 `https://github.com/HY-pt/human-ai-coevolution`。
2. 仓库是否为 Public。
3. 默认分支是否为 `main`。
4. README、AGENTS、CITATION.cff 和各目录文件是否成功上传。
5. 作者署名是否统一为 `HY-pt（酒心）`。
6. 是否意外添加 License、个人邮箱或其他未经授权的信息。
7. 首个 Commit 是否成功。

如果任何一步需要额外授权、遇到同名仓库、文件冲突或权限不足，请停止有风险的操作并报告，不要自行覆盖。

## 6. 项目内容原则

本仓库是个人开放研究笔记，不是同行评审论文。内容包含观察、推论、探索性假说和待验证问题。后续贡献应主动寻找反例、区分证据与推测，并保留原始思想记录及其版本历史。
