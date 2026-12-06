# База знаний Obsidian: правила для Claude Code

Личная база знаний DevOps-инженера. Язык заметок: русский, термины на английском. Для создания и правки заметок используй skill `obsidian-note`.

## Структура

| Папка | Что там | Трогать |
|---|---|---|
| `Home.md` | дашборд, ссылки на MOC верхнего уровня | только чтобы добавить новый MOC |
| `20_Areas/` | знания по областям: `AI`, `Computer_Science`, `Development`, `DevOps`, `Methodologies`, `OS`, `QA` | да |
| `30_Library/` | книги (`Books/<год>`), справочники, `Reading-list` | да, аккуратно |
| `35_live-strategy/` | жизненная стратегия: DevOps-roadmap, English C1, финансы, рутины. Вход: `Strategy MOC.md` | только по просьбе |
| `40_Vault_Maintenance/` | шаблоны (`Templates/`), теги, баннеры, картинки | шаблоны не менять |
| `50_persona/`, `01_Inbox/` | личное, вне git | не трогать |
| `.obsidian/` | настройки Obsidian | не трогать |

## Навигация через MOC

- У каждой области и крупной подпапки есть `<Имя> MOC.md`. Это главный способ навигации, а не папки.
- Новая заметка обязательно получает ссылку из ближайшего MOC и ссылку обратно на него в разделе «Связи».
- MOC оформлены как дашборд: frontmatter `cssclasses: [dashboard]`, `banner: "![[gruv-material-texture.png]]"`, цитата под заголовком, разделы с callouts (`[!abstract]`, `[!info]`, `[!tip]` ...), внутри callout строки вида `- **Подтема:** [[Заметка 1]] | [[Заметка 2]]` (в коде, чтобы не плодить пустые ссылки).

## Frontmatter заметки

```yaml
---
title: "Название"
aliases: []
tags:
  - area/devops        # область: area/<имя папки в 20_Areas, kebab-case>
  - topic/kubernetes   # 1–5 тем, kebab-case
type: theory           # theory | howto | reference | cheatsheet | troubleshooting | plan
status: draft          # draft | stable
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

При правке существующей заметки обновляй `updated`.

## Плагины, синтаксис которых можно использовать

Dataview, Templater, Tasks (задачи видны только с тегом `#todo`), Kanban, Excalidraw, Mermaid, PlantUML, Charts, Tracker, Banners, QuickAdd, Metadata Menu.

## Правила

- Перед созданием заметки ищи дубликаты (`grep -ril`). Дополнять лучше, чем плодить.
- Вики-ссылки только на существующие файлы. Имена файлов уникальны по всей базе, путь в ссылке не нужен (кроме `README` в `35_live-strategy`: там `[[35_live-strategy/01_devops-roadmap/README|...]]`).
- Мелкие заметки по одной теме лучше одной большой.
- Не коммить и не пушь. git делает владелец.
