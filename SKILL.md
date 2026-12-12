---
name: invariant-positive-prompt
description: >
  Find the invariant (first principle) in a skill, prompt, or situation, rewrite
  prohibitions into positive instructions, and self-check for ambiguity. Use when
  reviewing external prompts/skills, when a rule feels too rigid, or when wording
  keeps producing loophole behavior. Origin: Kang's method — scan for prohibitions,
  take them apart, rewrite positive (2026-12-11). Related: PROMPT-EVOLUTION
  first-principle section; Skill Gardener diagnose step.
---

# 不变量 · 正向提示词

三步，一块积木。

## 第一步：找不变量

看到一个 skill、一段提示词、一件事，先问：

- 它真正要解决的问题是什么？
- 哪些是不能变的（不变量），哪些是可以变的（变量）？
- 表面做法去掉以后，剩下的机制是什么？

例：音乐史剧本，不变量是内容，变量是字数。字数压内容，读起来就怪。

## 第二步：禁令转正向

扫一眼，先找禁令（不要、禁止、不许、只能）。逐条转：

- 不要说英文 → 用中文回答。
- 只能写三行 → 说清要什么：短句、留白、说完就停。
- 不要太长 → 内容说清就停，超了停下来讨论。

转的时候保留原意，只换方向：说要什么，不说不要什么。

## 第三步：自检歧义

转完逐条问：

- 这句话，还有没有第二种读法？
- 钻空子的读法是什么？（禁英文，答法文，就是钻空子）
- 程度词有锚吗？（简短、详细、适中——多短算简短？给例子或给范围）

有歧义就补锚点：给一个例子，或给一个可讨论的上限。

## 边界

- 红线不转正向绕开：安全、授权、史实这类边界，原文保留。
- 转完的规则先跑真实任务验证，再进正式 skill（园丁规矩：两次真实成功加作者批准才晋级）。
