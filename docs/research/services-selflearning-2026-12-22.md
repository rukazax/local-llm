# Самообучение «Сервисы» — еженедельный прогон 22.12.2026

Самообучение по теме «сервисы VPS/инфраструктура» (systemd, nginx, WireGuard, LiteLLM,
llama.cpp, vLLM/1Cat, LightRAG, restic, NUT, LUKS/TPM, nftables, SSH, мониторинг,
драйверы NVIDIA, контейнеры и виртуализация). Контур — `research/services/`;
недельный запуск — вторник 03:03 MSK; тяжёлые прогоны — через `x1o-study-lock`
(взять → прогон → release).

Отчёт `runs/2026-12-22-weekly/report.md` сгенерирован `tools/fullrun.py`; этот файл —
сводка с находками и практическими выводами.

## Что собрано

| Метрика | Было 15.12 | Стало 22.12 |
|---|---|---|
| работ в индексе | 124 | **402** |
| вендоров/проектов | 43 | **135** |
| тем (мультизапросы) | 47 | **54** |
| глубоко прочитано | 41 | **124** |
| recall@5 на 10 эталонных вопросах | 1.0 | **1.0** |
| selftest | 0 ошибок | **0 ошибок** |

- типы: `doc` 246, `release` 121, `rfc` 15, `issue` 9, `man` 6, `benchmark` 4, `spec` 1;
- уровни: `official` 247, `release` 121, `standard` 21, `issue` 9, `benchmark` 4;
- добавлено 92 новых вендора (GitHub-репозитории и официальные сайты: контейнеры и
  оркестрация, веб/прокси, DNS/VPN, бэкапы и СХД, мониторинг, безопасность, крипто,
  автоматизация, LLM-инференс и векторные БД);
- добавлено 7 тем: контейнеры/оркестрация, наблюдаемость, DNS-сервисы, виртуализация,
  управление секретами, инструменты бэкапа, сетевая безопасность;
- релизы/issue: 121 release и 9 issue (было 32 и 2); GitHub API — три батча по 16
  репозиториев через новую опцию `collect_releases.py --offset`;
- стандарты/спеки: 23 записи в `standards/seed.jsonl` (+6 RFC/man) и 12 в
  `registry/extra.jsonl` (+5 release notes/benchmark);
- недоступен один источник: `samba-doc` (`http_403`, WAF отдаёт 403 для urllib/curl;
  официальные man-страницы Samba нашему HTTP-клиенту также недоступны).

## Инструменты и исправления

- `tools/collect.py`: добавлен curl-fallback для сайтов, которые отдают тело/заголовок
  только через HTTP/2; это закрыло 4 из 5 «висящих» недоступных источников.
- `tools/deepread.py`: тот же curl-fallback; deepread второго батча потерял только
  `openresty-doc` по таймауту, после исправления полный прогон прошёл без ошибок.
- `tools/collect_releases.py`: добавлен `--offset`, чтобы собирать релизы не только
  у первых 16 репозиториев.
- `tools/litdb.py`: поиск ограничивает выдачу одним результатом на вендора
  (`--max-per-vendor`, по умолчанию 1; 0 — отключить). После роста корпуса recall@5
  просел 1.0 → 0.9 из-за трёх релизов одного вендора в топ-5; ограничение вернуло 1.0.
- `tools/fullrun.py`: обновлена формулировка пробелов в DASHBOARD (issue/benchmark
  всё ещё мало, до цели 100×100 работ далеко).
- Починены URL: Samba repo → GitHub-зеркало; `samba-doc` остался недоступен (403 WAF),
  cryptsetup docs → GitLab wiki, nftables man → netfilter, V100 datasheet и NVIDIA
  driver release notes → рабочие URL; добавлены старые/новые source-записи.

## Находки

1. **LightRAG 1.5.8: anchor развёртывания не входит в наш бэкап.**
   Upgrade notes v1.5.8 требуют хранить `WORKING_DIR/config_storage_anchor.json`
   и `<workspace>/kv_workspace_config.json` в бэкапах. На узле установлен
   LightRAG 1.5.8; оба файла есть (`/var/lib/lightrag/config_storage_anchor.json`,
   `/var/lib/lightrag/x1o/kv_workspace_config.json`), но `cmd_backup` в
   `/opt/x1o-memory/maintain.py` пакует только graph/vdb/doc-status/full-docs
   и kb/библиотеку. В архиве `memory-2026-12-12-0117.tar.gz` этих файлов нет
   (проверено `tar tzf`). Риск: восстановление из memory-бэкапа без anchor
   ломает привязку конфигурации и baseline эмбеддингов.
   Источник: https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8

2. **smartmontools 7.5: исправлены self-tests single-namespace NVMe.**
   На узле `smartmontools 7.4-2build1`, `smartd` активен; оба NVMe имеют один
   namespace. `smartctl -l selftest /dev/nvme0n1` возвращает
   `Read Self-test Log failed: Invalid Field in Command (0x002)`, а
   `/dev/nvme1n1` — `0x4002`. В release notes 7.5 прямо указано:
   `smartctl -t TEST: Fixed self-tests of single namespace NVMe devices`.
   Доступного обновления в Ubuntu-репозитории сейчас нет (candidate 7.4).
   Быть может, это баг 7.4, а не отказ дисков; после обновления проверить
   self-test log.
   Источник: https://github.com/smartmontools/smartmontools/releases/tag/RELEASE_7_5

3. **nginx: установленный Ubuntu-пакет уже содержит пять свежих CVE-патчей.**
   Upstream nginx 1.31.11 (09.12.2026) перечисляет шесть security-исправлений
   (CVE-2026-137663, -141128, -141132, -141133, -141135, -141138). На узле
   `nginx 1.24.0-2ubuntu7.23`; Ubuntu changelog содержит патчи для пяти из них
   (137663, 141128, 141132, 141133, 141138), `nginx -V` не содержит
   `http_v3_module`, поэтому HTTP/3 CVE-2026-141135 к этой сборке неприменим.
   Ручная установка mainline не нужна; держать distro-обновления.
   Источник: https://nginx.org/en/CHANGES

4. **systemd: известная ошибка NFTSet= при restart с KillMode=process.**
   Issue #45557 (systemd 262.2): при `KillMode=process` и оставшемся процессе
   в cgroup запись `NFTSet=` пропадает после restart и возвращается только
   после `daemon-reload`. На нашем systemd 255 `NFTSet=` в юнитах не найден,
   поэтому сейчас это не воспроизводится; учитывать при будущем hardening.
   Source — сообщение пользователя в GitHub issue, не наша проверка.
   https://github.com/systemd/systemd/issues/45557

5. **Restic 0.20.0 — актуальная версия для бэкапов (если/когда перейдём на restic).**
   В release notes 0.20.0 есть security-исправление `Fix #22178` (ownership при
   `restore --ownership-by-name`), а также исправления crash на truncated key/config,
   redaction пароля Swift в debug-логах, восстановление hard-linked файлов.
   На узле restic не установлен и в текущем бэкап-контуре не используется,
   поэтому это заметка на будущее, а не требуемое изменение сейчас.
   Источник: https://github.com/restic/restic/releases/tag/v0.20.0

## Что применить на узле

1. Включить в `cmd_backup` (`/opt/x1o-memory/maintain.py`) файлы
   `/var/lib/lightrag/config_storage_anchor.json` и
   `/var/lib/lightrag/x1o/kv_workspace_config.json`; проверить восстановление
   из нового архива и наличие обоих файлов в `tar tzf`. Пока это не сделано,
   memory-бэкап не является полным для LightRAG 1.5.8.
2. После появления `smartmontools 7.5` в Ubuntu/backports (или при сборке из upstream)
   обновить пакет и проверить `smartctl -l selftest` на обоих NVMe; до обновления
   не считать ошибку self-test log признаком умирающего диска.
3. Nginx не переводить на upstream mainline: установленный пакет уже
   содержит Ubuntu-патчи; `http_v3_module` отсутствует, поэтому HTTP/3 CVE
   не применим. Продолжать штатные `apt`/USN-обновления.
4. В юнитах с `KillMode=process` не включать `NFTSet=` до исправления systemd
   #45557 (или после restart проверять `nft list set` и делать `daemon-reload`).
5. Для новых источников, блокирующих urllib, использовать curl-fallback
   (уже встроен в collect/deepread); для ранжирования искать с ограничением
   `--max-per-vendor` (по умолчанию 1), чтобы релизы одного вендора не
   вытесняли остальные.

## Память и проверяемые предсказания

- KB: K-1651 (smartmontools 7.5 / single-namespace NVMe), K-1652 (LightRAG 1.5.8
  anchor/workspace config в бэкапах), K-1653 (nginx 1.31.11 CVE и distro-патчи),
  K-1654 (systemd NFTSet #45557).
- Общая память: сохранён факт о прогоне (402 работы, 135 вендоров, 54 темы,
  deepread 124, recall 1.0) и практических находках.
- `predictions.jsonl`: добавлены P-0004 (smartmontools 7.5 self-test log на NVMe)
  и P-0005 (наличие anchor/workspace config в новом memory-бэкапе).
- Книга/сводка: `самообучение-сервисы-сводка-22-12-2026-2ad10d` (books/LightRAG, темы services, local-llm, 4/4 чанков).

## Ошибки и исправления

- 16 ранее/сейчас недоступных URL заменены на рабочие; после curl-fallback
  осталась одна недоступная запись — `samba-doc` (403 WAF). Она зафиксирована
  в `runs/2026-12-22-weekly/errors.md`.
- `collect.py` изначально записывал 5 сайтов как timeout, хотя через curl они
  открывались; причина — urllib не дочитывал тело. Добавлен curl-fallback.
- `deepread.py` первый раз потерял `openresty-doc` по timeout; после
  curl-fallback ошибок глубокого чтения нет.
- После добавления 92 вендоров и 121 release recall@5 упал до 0.9: в топ-5
  попадали несколько релизов одного вендора (Q7 cryptsetup, Q10 prometheus).
  Введено ограничение 1 результат на вендора (CLI `--max-per-vendor`,
  по умолчанию 1), recall вернулся к 1.0 на 10 вопросах.
- Первый deepread-батч добавил 30 источников, второй — 29 (один timeout),
  полный прогон `fullrun.py --limit 30` довёл deepread до 124 без ошибок.

## Следующий шаг

- Добрать issue/benchmark: сейчас 9 issue и 4 benchmark; нужен отдельный
  поиск/seed для issue и воспроизводимых бенчмарков.
- Считать и публиковать per-topic покрытие: цель ≥110 источников на тему;
  текущие 402 работы распределены по 30 широким темам (максимум — containers 56,
  inference 42), до цели далеко.
- Обновить 100×100: 402 работы при 135 вендорах; следующие прогоны — новые
  релизы/issue и официальные release notes.
- `samba-doc` остаётся недоступным через наш HTTP-клиент; при необходимости
  использовать GitHub-репозиторий Samba (уже в индексе); сайт samba.org отдаёт 403 нашему HTTP-клиенту.
- Применить пункты 1–4 из «Что применить» в следующих окнах обслуживания
  (в этом прогоне изменения в системные файлы не вносились — ограничение задачи:
  писать только в `research/services`).

## Применение к памяти (x1o-memory-autoloop)

- 22.12.2026 07:40–07:46 UTC: `x1o-memory-autoloop` выполнен;
  `consolidate` — 1 кандидат из 2456 свежих чатов добавлен;
  сообщества графа — 25 (24 492 компоненты, 92 512 узлов, 183 035 связей);
  RAPTOR — 117 книг, обработана 1, вставлено в LightRAG 1;
- `memory-eval`: recall@1 0.077, MRR 0.247, falseInjection 0.333,
  gold hit@5 0.833, источников графа-сообществ 25;
  бенчмарки памяти: RU recall@5 0.5 (7/14), EN recall@5 1.0 (14/14).
- Сводка прогона добавлена в books/LightRAG (см. карточку
  «Самообучение «Сервисы» — сводка 22.12.2026», темы services, local-llm).
