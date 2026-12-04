# Рабочий процесс HE

## Роли и источник истины

Координатор владеет scope и принимает концептуальные/архитектурные решения. CLI-агент исполняет конкретное поручение, не расширяет scope и эскалирует решения за его границами. GitHub Issues и Project №8 — источник истины о работе. Не дублируй backlog в локальных файлах.

## Issue → Project → выполнение → PR

1. Найди существующий Issue до создания нового; проверь репозиторий, критерии приёмки, статус и блокировки. Создавай Issue только по поручению и с явным `--repo`.
2. Добавь Issue в [Project №8](https://github.com/users/lehater/projects/8), если он ещё не включён. Установи существующие Priority и Status, проверив ID через `gh project field-list`; item ID бери из `gh project item-list`.
3. Исполняй только задачу, готовую по её зависимостям и переданному scope. При изменениях кода используй branch/PR согласно правилам целевого репозитория.
4. В PR свяжи Issue, опиши результат и проверки. Закрытие/приёмка — по критериям Issue и решению координатора; затем актуализируй Project.

## Статусы и приоритеты

Project #8 использует Status: Preparing, Ready, Running, Review, Done; Priority: P0, P1, P2, P3. `Ready` означает, что работа может начаться с учётом блокировок. Не меняй схему полей без поручения. Идентификаторы полей и option ID не угадывай — перечитывай их перед изменениями.

```bash
gh project view 8 --owner lehater --format json
gh project field-list 8 --owner lehater --format json
gh project item-list 8 --owner lehater --limit 100 --format json
gh project item-edit --id "$ITEM_ID" --project-id "$PROJECT_ID" \
  --field-id "$FIELD_ID" --single-select-option-id "$OPTION_ID"
```

Для изменения вариантов существующего Status проверь GraphQL схему перед `updateProjectV2Field`:

```bash
gh api graphql -f query='query { __type(name:"UpdateProjectV2FieldInput") { inputFields { name type { kind name ofType { kind name ofType { kind name } } } } } }'
```

Передавать `singleSelectOptions` можно только для существующего поля. Сохраняй ID вариантов при переименовании, если они присутствуют; перечитай поле после mutation. Не создавай второе поле Status.

## Нативные зависимости

`Blocked by` — реальная блокировка выполнения. Устанавливай её REST API, передавая числовой database ID блокирующего Issue (`.id` из REST), не номер Issue и не GraphQL node ID:

```bash
BLOCKER_ID=$(gh api repos/OWNER/REPO/issues/BLOCKER --jq '.id')
gh api --method POST repos/OWNER/REPO/issues/BLOCKED/dependencies/blocked_by \
  -F issue_id="$BLOCKER_ID"
gh api repos/OWNER/REPO/issues/BLOCKED/dependencies/blocked_by
```

После любых изменений проверь все затронутые зависимости через GET. Не создавай циклов и не добавляй текстовую зависимость как замену нативной.

## CLI и Project

`gh issue list --repo OWNER/REPO --state all` используй перед созданием для поиска дубликатов; создание и добавление явно указывают репозиторий/владельца:

```bash
gh issue create --repo OWNER/REPO --title '...' --body '...'
gh project item-add 8 --owner lehater --url ISSUE_URL
```

Работай через доступный GitHub CLI/API. Перед записью проверь доступность repo/project и полномочия; после записи перечитай Project и Issues. Не обновляй CLI только ради отсутствующей команды — используй штатный REST/GraphQL endpoint или зафиксируй ограничение.
