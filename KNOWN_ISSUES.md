# KNOWN_ISSUES · markitdown · Волна ×5 (2026-11-09)

## Красные CI (было → после патча)

| Run | Что было | Диагноз | После |
|---|---|---|---|
| 42518816109 (20:11) | fork-diff failure, шаг «Дифф против апстрима и отчёт в issue» | `gh api` не знает флага `--quiet` — падение ПОСТПРОЦЕССА публикации; сам дифф против апстрима был посчитан | патч 5d3b901 (волна ×4): вывод подавлен `>/dev/null`; зелёный **42519069095** workflow_dispatch @ 5d3b901f (20:14) |

## Квирки
- Это ФОРК: файлы апстрима microsoft/markitdown не патчить; свои — только `.github/workflows/fork-diff.yml` и мемо. ×5-D: код не менял, только мемо (HEAD уже зелёный).
- dependabot.yml форка — апстримовский, не тронут.

## Зомби-очередь ×2 и отключённый тест-контур (2026-12-31, issue #6)

- 40 queued-прогонов (Dependabot/CodeQL dynamic, 2026-11-12…20): повторная попытка
  cancel по API → HTTP 409 «Cannot cancel a workflow run that has not been queued yet»
  на все 40 (платформенное ограничение dynamic-ранов, подтверждает KNOWN-квирк из #2).
  Зомби не исполнятся никогда: fork-очередь без раннеров; косметика, не риск.
- tests.yml перевключён через API (state: active), Actions permissions = enabled/all —
  workflow_dispatch при этом отдаёт HTTP 422 «Actions has been disabled for this repository».
  Диагноз: fork-level suspend Actions (платформенный флаг GitHub, не видимый в REST API;
  community discussions #209968/#210951/#214132/#214201). Снятие — только кнопка
  re-enable на вкладке Actions форка (владелец, браузер) либо GitHub Support.
