---
title: "Claude Code в Nix"
aliases:
  - programs.claude-code
  - Мой конфиг Claude Code
tags:
  - area/ai
  - topic/claude-code
  - topic/nixos
  - topic/declarative-config
type: howto
status: draft
created: 2026-10-31
updated: 2026-10-31
---

# Claude Code в Nix

> [!abstract] Кратко
> Весь мой конфиг Claude Code (правила, skills, команды, hooks, разрешения) лежит в `/etc/nixos/home/claude/` и раскладывается в `~/.claude/` модулем Home Manager `programs.claude-code`. Переустановил систему — `nh os switch`, и Claude Code настроен как раньше.

## Что где

```text
/etc/nixos/home/claude/
├── default.nix                  # модуль: settings, permissions, hooks
├── README.md
├── CLAUDE.md                    # -> ~/.claude/CLAUDE.md
├── skills/
│   ├── obsidian-note/SKILL.md   # -> ~/.claude/skills/obsidian-note/
│   └── vagrant-lab/SKILL.md     # -> ~/.claude/skills/vagrant-lab/
├── commands/                    # -> ~/.claude/commands/
│   ├── note.md  explain.md  cka-task.md  vault-review.md  en.md
└── hooks/
    └── guard-bash.sh            # -> ~/.claude/hooks/ (executable)
```

Что делает каждый файл: [[Skills и slash-команды]], [[Hooks]], [[Разрешения и автономия]], [[CLAUDE.md и память]].

## Подключить (делаю сам)

- [ ] `home/home.nix` → в `imports` добавить `./claude` #todo
- [ ] `home/dev.nix` → убрать `claude-code` из `home.packages` (пакет теперь ставит модуль) #todo
- [ ] `git -C /etc/nixos add home/claude` #todo
- [ ] `nh os switch --ask`, посмотреть diff #todo
- [ ] В новой сессии `claude`: `/memory`, `/hooks`, `/permissions` — всё на месте; набрать `/` — видны `/note`, `/explain` #todo

> [!info] Проверено до подключения
> Модуль вычисляется вместе с моим flake: `nix eval` поверх `nixosConfigurations.gigabyte-nixos` с этим модулем выдаёт `home-manager-generation.drv` без ошибок и создаёт `~/.claude/CLAUDE.md`, `commands`, `hooks/guard-bash.sh`, `skills/obsidian-note`, `skills/vagrant-lab`.

## Важные решения в модуле

### `mutableSettings = true`

По умолчанию Home Manager делает `settings.json` симлинком в `/nix/store`, который **только для чтения**. Тогда `/plugin install`, `/model`, `/config` не смогут сохранить настройки. С `mutableSettings = true` файл остаётся обычным, а при каждом `switch` объявленные в Nix ключи накладываются поверх (через `jq`, Nix побеждает). Остальное (`enabledPlugins`, `modelSettings`) не трогается.

> [!warning] Удаление не синхронизируется
> Убрал правило из Nix — из `settings.json` оно само не исчезнет. Удалить руками.

### Skills по одному

```nix
skills = {
  obsidian-note = ./skills/obsidian-note;
  vagrant-lab = ./skills/vagrant-lab;
};
```

Вариант `skills = ./skills;` заменил бы симлинком весь `~/.claude/skills`, а туда Claude Code пишет сам (`skills/synced`). Поэтому каждый skill отдельной строкой.

### Hooks через пакеты Nix

```nix
command = ''${pkgs.libnotify}/bin/notify-send "Claude Code" "$(${pkgs.jq}/bin/jq -r .message)"'';
```

`notify-send` в системе не установлен, но Nix подставит полный путь к нему в `/nix/store`. Ставить пакет глобально не нужно.

## Добавить что-то новое

| Хочу | Куда |
|---|---|
| Новое правило для всех сессий | `CLAUDE.md` или `programs.claude-code.rules.<имя>` |
| Новую команду | файл в `commands/`, имя файла = имя команды |
| Новый skill | папка в `skills/` + строка в `skills = { ... }` |
| Субагента | `programs.claude-code.agents.<имя> = ./agents/<имя>.md;` |
| MCP-сервер | `programs.claude-code.mcpServers.<имя> = { command = ...; args = [ ... ]; };` |
| Разрешение | `settings.permissions.allow/ask/deny` |

После любой правки: `git add`, `nh os switch`. Новая сессия `claude` подхватит изменения.

Все опции модуля:
```bash
d=$(nix eval --impure --raw --expr '(builtins.getFlake "/etc/nixos").inputs.home-manager.outPath')
less $d/modules/programs/claude-code/options.nix
```

## Связи
- [[AI MOC]]
- [[Моя система NixOS]]
- [[NixOS]]

## Источники
- https://github.com/nix-community/home-manager/tree/master/modules/programs/claude-code
