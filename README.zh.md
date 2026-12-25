<p align="center">
  <img src="assets/kill-skill.svg" width="330" alt="kill-skill">
</p>

<p align="center"><strong>模型在进步，哪些 Skill 该杀掉了？</strong></p>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b></p>

<p align="center">
  <a href="SKILL.md"><img alt="SKILL.md: 470 bytes" src="https://img.shields.io/badge/SKILL.md-470_bytes-e52226?style=flat-square"></a>
  <img alt="Zero dependencies" src="https://img.shields.io/badge/dependencies-0-282b30?style=flat-square">
  <a href="LICENSE"><img alt="License: MITNC-1.0" src="https://img.shields.io/badge/license-MITNC--1.0-282b30?style=flat-square"></a>
  <a href="https://github.com/GIT121995/kill-skill/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/GIT121995/kill-skill?style=flat-square&amp;label=stars&amp;color=282b30"></a>
</p>

**kill-skill** 帮你审查写给 AI Agent 的规则。它只问两个问题。

> 删掉它，什么会坏？<br>
> 留着它，代价是什么？

## 试一试

在 Agent 的个人技能目录下新建 `kill-skill` 文件夹，把 [SKILL.md](SKILL.md) 放进去。使用 Codex 时，文件路径为 `~/.codex/skills/kill-skill/SKILL.md`。

选一个你常用的 Skill，告诉 Agent 你想改善哪件事。

> 用 $kill-skill 审查我的学习技能。删掉哪些步骤能让我更早开始练习，又不会提前泄露答案？

## 保留、精简，还是杀掉？

| 学习技能里的规则 | 判断 |
| --- | --- |
| 等我答完再公布答案。 | **保留。** 给我独立思考的机会。 |
| 每次练习前先讲十个术语。 | **精简。** 用到哪个再讲哪个。 |
| 每次上课前都调用一个已下线的题库服务。 | **杀掉。** 这次调用注定会失败。 |

默认只读。删掉规则前，先拿真实任务试试。

**如果这个 Skill 也该死，那就杀掉它。**
