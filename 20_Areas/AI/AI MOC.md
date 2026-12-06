---
cssclasses:
  - dashboard
banner: "![[gruv-material-texture.png]]"
---
# AI MOC

> "ИИ ускоряет мелочи, чтобы голова оставалась для важного. Понимание остаётся за мной."

---

## Старт
> [!abstract] Читать первым
> - **Кто я для ИИ:** [[Мой профиль для ИИ]] (цели, правила, из чего собран глобальный `CLAUDE.md`)
> - **Мой день с ИИ:** [[Мой workflow с ИИ]]
> - **Что делать по шагам:** [[Сценарии работы с ИИ]] (учёба, CKA, скрипты, дебаг, документация, NixOS, ревью)

## Модели и сервисы
> [!info] Что выбрать под задачу
> - **Claude:** [[Модели Claude]] (Haiku, Sonnet, Opus, Fable, уровни effort, лимиты Pro)
> - **Сравнение:** [[Сравнение ИИ-сервисов]] (Claude, ChatGPT, Gemini)

## Claude Code
> [!example] Инструмент в терминале
> - **Основы:** [[Claude Code — основы]] | [[Claude Code — скорость и лимиты]]
> - **Контекст и память:** [[CLAUDE.md и память]]
> - **Расширение:** [[Skills и slash-команды]] | [[Hooks]] | [[Субагенты]] | [[MCP-серверы]]
> - **Плагины:** [[Плагины Claude Code]] | [[Superpowers]]
> - **Безопасность:** [[Разрешения и автономия]]
> - **Мой конфиг:** [[Claude Code в Nix]] (`/etc/nixos/home/claude`)

## Промпты
> [!tip] Готовые формулировки
> - **DevOps:** [[Промпты для DevOps]] (скрипты, Vagrant, Kubernetes, разбор проекта)
> - **База знаний:** [[Промпты для Obsidian]] (заметки по действиям, связи, ревью)

## Учёба
> [!success] ИИ как репетитор, а не как шпаргалка
> - **CKA:** [[ИИ для подготовки к CKA]]
> - **Английский:** [[ИИ для английского]]

---

```mermaid
flowchart LR
    P["Мой профиль"] --> C["CLAUDE.md"]
    C --> CC["Claude Code"]
    CC --> S["Skills и команды"]
    CC --> H["Hooks"]
    CC --> A["Субагенты"]
    CC --> M["MCP"]
    S --> W["Workflow"]
    W --> N["Заметки в базе"]
    W --> L["Лабы CKA"]
    N --> R["/vault-review"]
```

## Все заметки раздела

```dataview
TABLE WITHOUT ID
  file.link AS "Заметка",
  type AS "Тип",
  status AS "Статус",
  updated AS "Обновлено"
FROM "20_Areas/AI"
WHERE file.name != this.file.name AND file.name != "QANDA"
SORT file.name ASC
```

---
См. также: [[Strategy MOC]] | [[DevOps MOC]] | [[Home]]
