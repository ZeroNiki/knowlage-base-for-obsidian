---
title: "Hooks"
aliases:
  - Claude Code hooks
  - Хуки Claude Code
tags:
  - area/ai
  - topic/claude-code
  - topic/bash
type: theory
status: stable
created: 2026-10-31
updated: 2026-10-31
---

# Hooks

> [!abstract] Кратко
> Hook — shell-команда, которую запускает **сам Claude Code** (а не модель) в определённый момент: перед командой, после правки файла, когда ответ готов. Модель не может hook пропустить или «забыть», поэтому это место для жёстких правил.

## Разница с CLAUDE.md

`CLAUDE.md` — просьба: «не делай force push». Модель обычно слушается, но может ошибиться. Hook — шлагбаум: команда с `--force` физически не выполнится.

## События

| Событие | Когда | Пример |
|---|---|---|
| `PreToolUse` | перед вызовом инструмента | Заблокировать опасную команду |
| `PostToolUse` | после вызова | Отформатировать файл после `Edit` (`nixfmt`, `shfmt`) |
| `UserPromptSubmit` | когда я отправил запрос | Добавить в контекст текущую ветку git |
| `Notification` | Claude ждёт ответа или разрешения | Уведомление на рабочий стол |
| `Stop` | Claude закончил ответ | Звук или уведомление «готово» |
| `SessionStart` | начало сессии | Вывести статус кластера |

## Как устроен

Hook получает на stdin JSON с деталями события. Для `PreToolUse` с Bash:

```json
{ "tool_name": "Bash", "tool_input": { "command": "kubectl delete ns prod" } }
```

Код выхода решает судьбу:
- `0` — всё нормально, продолжаем;
- `2` — **блок**, текст из stderr уходит модели как причина;
- другое — ошибка hook, показывается мне, действие не блокируется.

Описание в `settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash",
        "hooks": [ { "type": "command", "command": "~/.claude/hooks/guard-bash.sh" } ] }
    ]
  }
}
```

`matcher` — имя инструмента или регулярка (`Edit|Write`). Без `matcher` hook срабатывает на всё событие.

## Мои hooks

| Hook | Событие | Что делает |
|---|---|---|
| `guard-bash.sh` | `PreToolUse` / Bash | Блокирует `rm -rf /` и `~`, `mkfs`, `dd` на устройство, `git push --force`, `terraform destroy`, `kubectl delete ns` и `--all`, `nix-collect-garbage -d` |
| уведомление | `Notification` | `notify-send "Claude Code" "<сообщение>"` → mako |
| уведомление | `Stop` | `notify-send -u low "Ответ готов"` |

Проверить hook руками без Claude:

```bash
echo '{"tool_input":{"command":"kubectl delete ns prod"}}' | ~/.claude/hooks/guard-bash.sh; echo "exit=$?"
# Заблокировано хуком guard-bash: массовое удаление в Kubernetes ...
# exit=2
```

> [!warning] Hook — не замена разрешениям
> Hook ловит только шаблоны, которые я в него вписал. Обычное «спроси перед `kubectl apply`» делается через `permissions.ask` ([[Разрешения и автономия]]). Hook — последняя линия для катастрофических команд, работает даже в auto и bypass режимах.

## Отладка

- `/hooks` — какие hooks загружены.
- `claude --debug hooks` — подробный лог срабатываний.
- `claude --bare` — запустить без hooks, если hook сломался и мешает.

## Связи
- [[AI MOC]]
- [[Разрешения и автономия]]
- [[Claude Code в Nix]]

## Источники
- https://docs.anthropic.com/en/docs/claude-code/hooks
