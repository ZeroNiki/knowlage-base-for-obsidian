---
title: "MCP-серверы"
aliases:
  - MCP
  - Model Context Protocol
tags:
  - area/ai
  - topic/claude-code
  - topic/mcp
type: theory
status: draft
created: 2026-10-31
updated: 2026-10-31
---

# MCP-серверы

> [!abstract] Кратко
> MCP (Model Context Protocol) — стандартный «разъём», через который ИИ подключается к внешним системам: GitLab, базам данных, документации, трекерам. MCP-сервер — программа, которая говорит «вот мои инструменты: `list_issues`, `create_mr` ...», и Claude может их вызывать.

## На пальцах

Claude Code из коробки умеет работать с файлами и shell. Если нужна система, у которой есть хорошая CLI (`kubectl`, `glab`, `git`), MCP не нужен: Claude просто запускает команду. MCP нужен там, где CLI нет или где нужен структурированный доступ (API с авторизацией, поиск по документации).

```mermaid
flowchart LR
    C["Claude Code"] -->|"stdio или HTTP"| M1["MCP: GitLab"]
    C --> M2["MCP: документация"]
    C --> B["Bash: kubectl, glab, git"]
    M1 --> GL["GitLab API"]
    M2 --> D["Свежие доки<br/>библиотек"]
```

## Команды

```bash
claude mcp list                                   # что подключено
claude mcp add <имя> -- <команда> [аргументы]     # локальный сервер (stdio)
claude mcp add --transport http <имя> <url>       # удалённый сервер
claude mcp add -s user <имя> -- <команда>         # для всех проектов, а не только текущего
claude mcp remove <имя>
```

Внутри сессии: `/mcp` — статус серверов и авторизация.

| Scope | Где хранится | Кому виден |
|---|---|---|
| `local` (по умолчанию) | `~/.claude.json`, для текущего проекта | только мне, в этом проекте |
| `project` | `.mcp.json` в репозитории | всем, кто клонирует |
| `user` | `~/.claude.json` | мне, во всех проектах |

## Что имеет смысл подключить мне

| Сервер | Зачем | Статус |
|---|---|---|
| **GitLab** через `glab mcp serve` | Issues, MR, пайплайны housing-hunter (там `.gitlab-ci.yml`) | glab 1.114 умеет, **experimental** |
| **Документация** (например, Context7) | Свежие доки библиотек и инструментов вместо устаревших знаний модели | проверить |
| **Outline** | Писать отчёты прямо в self-hosted Outline (см. [[Outline API загрузка Markdown и работа с документами]]) | проверить, есть ли MCP у версии Outline на стенде |

- [ ] Попробовать `claude mcp add gitlab -- glab mcp serve` на housing-hunter #todo

> [!warning] Kubernetes лучше через `kubectl`
> MCP-серверы для Kubernetes существуют, но для меня проще и безопаснее `kubectl` через Bash: его команды видны, а разрешения настроены (`get/describe/logs` — свободно, `apply/delete` — спросить). Для CKA полезнее видеть настоящие команды.

> [!warning] Каждый сервер — это контекст и доверие
> Описания инструментов всех подключённых серверов занимают контекст в каждой сессии. И сервер может прочитать то, к чему у него есть доступ. Подключать только то, чем пользуюсь, и только из проверенных источников.

## Связи
- [[AI MOC]]
- [[Плагины Claude Code]]
- [[Разрешения и автономия]]

## Источники
- https://docs.anthropic.com/en/docs/claude-code/mcp
- https://modelcontextprotocol.io
- `glab mcp --help`
