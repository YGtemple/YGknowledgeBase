<div align="right">

**[English](README.md)** · [简体中文](README.zh-CN.md)

</div>

# YGknowledgeBase

A bilingual AI glossary — every term gets a plain-language explanation and a prompt template you can copy.

<sub>CSS · static, no build step</sub>

---

## Why plain language

AI terminology is unusually bad at explaining itself. "Context window" means nothing until someone says "how much of the conversation the model can still see at once". A definition that restates the name has not defined anything.

So each entry has two parts:

| Part | Purpose |
|---|---|
| Plain explanation | what it actually means, in ordinary words |
| Copyable prompt | how to use it — a template with the variable part marked |

The second part is what separates this from a glossary. Knowing what "few-shot prompting" means does not help; having a template you can paste does.

## Scope

Terms are grouped by function rather than alphabetically — prompting, models, retrieval, evaluation, tooling — because someone looking up a term usually knows what they are trying to do.

Each entry carries both Chinese and English naming, since the same concept often circulates under a translated name and an English one, and readers meet both.

## Layout

```
index.html      the glossary
styles/         CSS
data/           term entries
```

## Running

Open `index.html`. No server, no build.

## License

MIT
