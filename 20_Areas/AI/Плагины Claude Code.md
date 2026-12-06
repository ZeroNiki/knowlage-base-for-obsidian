---
title: "Плагины Claude Code"
aliases:
  - Claude Code plugins
tags:
  - area/ai
  - topic/claude-code
type: reference
status: stable
created: 2026-10-31
updated: 2026-10-31
---

# Плагины Claude Code

> [!abstract] Кратко
> Плагин — архив с готовыми skills, командами, hooks, субагентами и MCP-серверами, который ставится одной командой. Marketplace — git-репозиторий со списком плагинов.

## Команды

```text
/plugin                                       # меню: установленные, поиск, включить/выключить
/plugin marketplace add <owner>/<repo>        # подключить marketplace с GitHub
/plugin install <плагин>@<marketplace>        # установить
```

Из терминала то же самое: `claude plugin ...`. Список включённых хранится в `~/.claude/settings.json` → `enabledPlugins`.

## Что у меня стоит

| Плагин | Откуда | Что даёт | Когда использовать |
|---|---|---|---|
| **superpowers** | `claude-plugins-official` | Процесс: brainstorming → план → выполнение → проверка | Большие задачи. Подробно: [[Superpowers]] |
| **humanizer** | `blader/humanizer` | Skill, который убирает «AI-стиль» из текста | Перед публикацией README, поста, письма: «прогони через humanizer» |
| **last30days** | `mvanhorn/last30days-skill` | Что пишут о теме за последние 30 дней: Reddit, HN, GitHub, X, YouTube | «Что сейчас говорят про Kyverno vs OPA», выбор инструмента |
| **clangd-lsp** | `claude-plugins-official` | LSP для C/C++: Claude видит ошибки компиляции и переходы по коду | Задания School 21 на C/C++ |

> [!tip] humanizer и мой стиль
> Я не люблю AI-стиль. Для текстов, которые читают люди (README портфолио на английском, отчёты в Outline), последний шаг — `/humanizer:humanizer` или просьба «перепиши через humanizer».

## Как выбирать новые

1. Нужна конкретная боль, а не «интересный плагин».
2. Посмотреть репозиторий: что внутри (skills, hooks, MCP). Hooks и MCP из чужого плагина выполняют код на моей машине.
3. Каждый плагин добавляет описания skills в контекст. Десять плагинов = медленнее и дороже каждая сессия.
4. Не прижился за две недели — выключить в `/plugin`.

## Плагины и Nix

Плагины, поставленные через `/plugin`, живут в `~/.claude/plugins` и пишут в `settings.json`. Поэтому в моём модуле `mutableSettings = true`: Nix не мешает `/plugin` записывать. Поставить плагин декларативно тоже можно (`programs.claude-code.plugins` + `fetchFromGitHub`), но обновлять его тогда приходится вручную через хеш. Пока проще `/plugin`. Подробно: [[Claude Code в Nix]].

## Связи
- [[AI MOC]]
- [[Superpowers]]
- [[Skills и slash-команды]]
