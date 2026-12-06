---
title: "Skills и slash-команды"
aliases:
  - Skills
  - Slash commands
tags:
  - area/ai
  - topic/claude-code
type: theory
status: stable
created: 2026-10-31
updated: 2026-10-31
---

# Skills и slash-команды

> [!abstract] Кратко
> **Slash-команда** — сохранённый промпт, который я вызываю сам: `/note`. **Skill** — инструкция, которую Claude подгружает **сам**, когда видит подходящую задачу. Обе вещи — просто Markdown-файлы.

## Разница на пальцах

- Команда — кнопка на пульте. Нажал, сработало.
- Skill — должностная инструкция в шкафу. Сотрудник сам достаёт её, когда берётся за такую работу. В шкафу видны только корешки (поле `description`), сама инструкция читается, только когда нужна. Поэтому skills почти не тратят контекст.

| | Slash-команда | Skill |
|---|---|---|
| Кто запускает | я, `/имя` | Claude, по `description` (или я, `/имя`) |
| Файл | `~/.claude/commands/<имя>.md` | `~/.claude/skills/<имя>/SKILL.md` |
| Аргументы | `$ARGUMENTS` | из контекста задачи |
| Можно приложить файлы | нет | да: скрипты, шаблоны рядом с `SKILL.md` |
| Когда выбирать | повторяю один и тот же запрос | Claude должен сам вспоминать правила в нужный момент |

## Устройство команды

```markdown
---
description: Объяснить тему «на пальцах»
argument-hint: <тема>
allowed-tools: Bash(git log *)
---
Объясни: $ARGUMENTS
Состояние: !`git status`
```

- `$ARGUMENTS` — всё, что написано после `/explain`.
- `` !`команда` `` — выполнить команду до отправки промпта и вставить вывод. Команда должна быть в `allowed-tools`.
- `@файл` внутри команды — прикрепить файл.

## Устройство skill

```markdown
---
name: obsidian-note
description: Use when creating or linking a note in the Obsidian vault ...
---
# Инструкция
Шаги, правила, шаблон.
```

> [!tip] `description` решает всё
> Claude видит только `description` и по нему решает, грузить ли skill. Писать: **когда** использовать («Use when ...»), с ключевыми словами задачи. Плохо: «Skill для заметок». Хорошо: «Use when creating, rewriting or linking a note in the Obsidian vault».

## Мои

| Имя | Тип | Что делает |
|---|---|---|
| `obsidian-note` | skill | Заметка по правилам базы: место, дубликаты, frontmatter, ссылка из MOC |
| `vagrant-lab` | skill | Vagrantfile под libvirt, kubeadm-стенды, не решает учебную задачу за меня |
| `/note [тема]` | команда | Записать сессию или тему в заметку (через `obsidian-note`) |
| `/explain <тема>` | команда | Объяснение на пальцах + команды «потрогать» + вопросы для самопроверки |
| `/cka-task [тема]` | команда | Задача в формате CKA без решения |
| `/vault-review` | команда | Еженедельное ревью базы по `git log` |
| `/en <текст>` | команда | Разбор английского текста |

Исходники: `/etc/nixos/home/claude/{skills,commands}`. Подключение: [[Claude Code в Nix]].

## Как придумать новую

Когда замечаю, что пишу Claude одно и то же в третий раз — это команда. Когда Claude раз за разом нарушает одни и те же правила в одном типе задач — это skill. Для написания skill есть skill `superpowers:writing-skills`.

## Связи
- [[AI MOC]]
- [[CLAUDE.md и память]]
- [[Плагины Claude Code]]

## Источники
- https://docs.anthropic.com/en/docs/claude-code/skills
- https://docs.anthropic.com/en/docs/claude-code/slash-commands
