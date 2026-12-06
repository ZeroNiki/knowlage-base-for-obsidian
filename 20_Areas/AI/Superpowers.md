---
title: "Superpowers"
aliases:
  - superpowers plugin
tags:
  - area/ai
  - topic/claude-code
type: howto
status: stable
created: 2026-10-31
updated: 2026-10-31
---

# Superpowers

> [!abstract] Кратко
> Superpowers — плагин, который учит Claude работать как дисциплинированный инженер: сначала выяснить, что нужно, потом написать план, потом делать по плану, потом проверить. Это набор skills, которые Claude обязан вызывать перед задачей. На больших задачах это спасает, на мелких — тормозит.

## Как он работает

При старте каждой сессии плагин через hook `SessionStart` вставляет в контекст правило: «если есть хоть 1% шанс, что skill подходит, вызови его». Дальше Claude сам выбирает skill по типу задачи.

```mermaid
flowchart LR
    T["Задача"] --> B["brainstorming<br/>вопросы, варианты,<br/>согласование"]
    B --> P["writing-plans<br/>план по шагам"]
    P --> E["executing-plans<br/>или subagent-driven-development"]
    E --> V["verification-before-completion<br/>доказать, что работает"]
    V --> F["finishing-a-development-branch<br/>merge / PR"]
    Bug["Баг"] --> D["systematic-debugging<br/>причина до исправления"]
```

## Главные skills

| Skill | Когда срабатывает | Что делает |
|---|---|---|
| `brainstorming` | «сделай X», новая фича, что-то творческое | Задаёт вопросы по одному, предлагает 2–3 подхода, пишет спецификацию |
| `writing-plans` | есть требования, задача на несколько шагов | План: какие файлы, какие шаги, как проверить |
| `executing-plans` | есть план | Идёт по плану сам, с контрольными точками |
| `subagent-driven-development` | план с независимыми задачами | Раздаёт задачи субагентам ([[Субагенты]]) |
| `systematic-debugging` | ошибка, падает тест, странное поведение | Сначала воспроизвести и найти причину, потом чинить |
| `test-driven-development` | новый код | Сначала тест, потом код |
| `verification-before-completion` | перед «готово» | Запустить проверку и показать вывод |
| `writing-skills` | создать свой skill | Как написать и проверить skill |

## Когда он полезен мне

- Новый проект или крупная доработка (новый сервис в housing-hunter, стенд из 5 ВМ).
- Дебаг, где я не понимаю причину: `systematic-debugging` не даст Claude «починить» симптом.
- Перед «готово»: `verification-before-completion` заставляет реально запустить `nix flake check`, `pytest`, `vagrant validate`.

## Когда мешает

- Мелкие задачи: «поправь опечатку», «добавь пакет в home.nix», «объясни флаг». Brainstorming на такое — потеря времени.
- Учебные объяснения: процесс тут лишний.

**Как обойти:** прямо сказать в запросе: «без brainstorming и плана, задача маленькая, сразу сделай». Мои инструкции важнее инструкций плагина — это написано в самом superpowers.

> [!tip] Ручной вызов
> Можно не ждать, пока сработает: `/superpowers:systematic-debugging` или «используй brainstorming». Отключить на время: `/plugin` → superpowers → disable.

> [!info] Почему кажется непонятным
> Процесс почти невидим: Claude вызывает skills сам, и в выводе видно только «Using brainstorming to ...». Если Claude задаёт много вопросов перед простой задачей — это brainstorming, его можно остановить словами «хватит вопросов, делай».

## Связи
- [[AI MOC]]
- [[Плагины Claude Code]]
- [[Claude Code — скорость и лимиты]]

## Источники
- https://github.com/obra/superpowers
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/*/skills/`
