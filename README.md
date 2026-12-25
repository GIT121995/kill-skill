<p align="center">
  <img src="assets/kill-skill.svg" width="330" alt="kill-skill">
</p>

<p align="center"><strong>As models improve, which skills should we kill?</strong></p>

<p align="center"><b>English</b> · <a href="README.zh.md">简体中文</a></p>

<p align="center">
  <a href="SKILL.md"><img alt="SKILL.md: 470 bytes" src="https://img.shields.io/badge/SKILL.md-470_bytes-e52226?style=flat-square"></a>
  <img alt="Zero dependencies" src="https://img.shields.io/badge/dependencies-0-282b30?style=flat-square">
  <a href="LICENSE"><img alt="License: MITNC-1.0" src="https://img.shields.io/badge/license-MITNC--1.0-282b30?style=flat-square"></a>
  <a href="https://github.com/GIT121995/kill-skill/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/GIT121995/kill-skill?style=flat-square&amp;label=stars&amp;color=282b30"></a>
</p>

**kill-skill** reviews the rules you give an AI agent. It asks two questions.

> What breaks if we remove it?<br>
> What does it cost if we keep it?

## Try it

Save [SKILL.md](SKILL.md) in a folder named `kill-skill` inside your agent’s skills directory. For Codex, use `~/.codex/skills/kill-skill/SKILL.md`.

Give your agent a skill to review and a task you care about.

> Use $kill-skill to review my tutoring skill. Which steps could we cut so I can start practicing sooner without seeing the answers too early?

## Keep, simplify, or kill?

| Rule in the tutoring skill | Verdict |
| --- | --- |
| Wait for my answer before showing the solution. | **Keep.** I need a chance to think. |
| Explain ten terms before every exercise. | **Simplify.** Introduce each term when I need it. |
| Call a retired quiz service before every lesson. | **Kill.** The call always fails. |

Reviews are read-only by default. Test the change on a real task before you drop the rule.

**Kill this skill too, if it deserves it.**
