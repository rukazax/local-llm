# Самообучение «Сервисы» — еженедельный прогон 29.12.2026

Самообучение по теме «сервисы VPS/инфраструктура» (systemd, nginx, WireGuard, LiteLLM,
llama.cpp, vLLM/1Cat, LightRAG, restic, NUT, LUKS/TPM, nftables, SSH, мониторинг,
драйверы NVIDIA, контейнеры, базы данных, поисковые и logging-сервисы).
Контур — `research/services/`; прогон — `2026-12-29-weekly`.

Полный отчёт `runs/2026-12-29-weekly/report.md` сгенерирован `tools/fullrun.py`;
этот файл — сводка с находками, проверками узла и практическими выводами.

## Что собрано

| Метрика | 22.12.2026 | 29.12.2026 |
|---|---|---|
| работ в индексе | 402 | **623** |
| вендоров в индексе | 135 | **180** |
| записей в `vendors.jsonl` | 133 | **175** |
| тем (мультизапросы) | 54 | **62** |
| глубоко прочитано | 124 | **213** |
| release | 121 | **261** |
| issue | 9 | **12** |
| benchmark | 4 | **7** |
| recall@5 | 1.0 (10 вопросов) | **1.0 (15 вопросов)** |
| недоступных источников | 1 | **0** |
| тем с покрытием <110 (FTS-прокси) | не измерялось | **31 из 62**, минимум 11 |

- типы: `doc` 317, `release` 261, `rfc` 15, `issue` 12, `man` 10, `benchmark` 7, `spec` 1;
- уровни: `official` 318, `release` 261, `standard` 25, `issue` 12, `benchmark` 7;
- добавлено **42 новых вендора**: базы данных и кэши (Redis, Valkey, MariaDB, MySQL,
  MongoDB, SQLite, ClickHouse, Memcached), поисковые движки (Meilisearch, Typesense,
  Elasticsearch, OpenSearch), SSH-сервисы (Dropbear, SSHGuard, Autossh, SSHFS), сбор
  логов (syslog-ng, Fluentd, Logstash), веб-панели (Portainer, Cockpit, Homepage),
  таймеры/init (systemd-cron, anacron, OpenRC, runit), hardening (OpenSCAP, USBGuard),
  KVM (Quickemu), синхронизация (rsync, Unison), PKI (step-ca, acme.sh), экспортёры
  (blackbox-exporter, process-exporter), API-шлюзы (Kong, APISIX), сеть/безопасность
  (UFW), RAID/LVM (mdadm, lvm2), контейнерные утилиты (Distribution, Skopeo);
- добавлено 8 тем: `databases-core`, `search-engines`, `ssh-services`, `logging-stack`,
  `web-panels`, `raid-lvm`, `gateway-apis`, `init-systems`;
- стандарты: 27 записей (было 23; добавлены man-страницы sshguard, ufw, lvm,
  systemd-journald); extra: 19 записей (было 12; добавлены sysbench, fio, iperf3,
  release notes OpenSSH и Valkey, release notes/security advisory MariaDB 10.11.20);
- GitHub API: использовано 60/60 запросов; релизы для 34 новых GitHub-вендоров,
  issue для 4 репозиториев и ещё 22 старых репозитория (offset 48 и 64; один запрос — лимит);
- deepread: +89 страниц (включая 78 по новым темам), ошибок чтения нет;
- исправлены два недоступных источника: Samba docs переведён на официальную
  man-страницу `smb.conf`, sshguard — на Debian manpage (Ubuntu-страница отдавала таймаут);
  итого `bad=0`.

## Находки

1. **MariaDB 10.11.14 на узле уязвима к критическому RCE через `RPAD()`.**
   Официальный advisory **GHSA-5f8v-c933-4pq5** (MDEV-41496) от 16.12.2026:
   переполнение буфера в `RPAD()` при смене character set пользовательской
   переменной; **Critical, CVSS 9.9**, любой аутентифицированный пользователь,
   **workaround отсутствует**, продемонстрирован RCE. Затронуты 10.11.1–10.11.19,
   11.4.1–11.4.13, 11.8.1–11.8.9, 12.3.1–12.3.3, 13.0.1–13.1.1; исправлено
   в 10.11.20, 11.4.14, 11.8.10, 12.3.4, 13.1.2.
   Проверка узла: установлена MariaDB **10.11.14-0ubuntu0.24.04.1**, сервис
   активен, слушает только **127.0.0.1:3306**; локальные пользователи — drupal,
   mariadb.sys, mysql, root. В `noble-updates` на 29.12.2026 кандидат всё ещё
   10.11.14, changelog пакета от Oct 2025 без этого исправления.
   Источники: https://github.com/MariaDB/server/security/advisories/GHSA-5f8v-c933-4pq5 ,
   https://mariadb.com/docs/release-notes/community-server/10.11/10.11.20

2. **rsync: закрыты CVE-2026-155834 и CVE-2026-155835 в daemon `auth users`.**
   Официальные релизы **rsync 3.2.9 (3.2 LTS) и 3.5.3** от 28.12.2026 закрывают
   две ошибки авторизации daemon-правил `auth users` (регистр имени пользователя
   и проверка `@group` по UID/разрешённому аккаунту) и несколько багов, грозящих
   потерей данных. Затронуты 3.1.0–3.2.8 и 3.3.0–3.5.2; для эксплуатации нужен
   rsync daemon с `auth users` и принятым паролем.
   Проверка узла: rsync **3.2.8-0ubuntu0.24.04.2**; `rsync.service` inactive и
   disabled, `/etc/rsyncd.conf` нет, TCP/873 не слушается. Исправленного кандидата
   в Ubuntu пока нет.
   Источник: https://github.com/RsyncProject/rsync/releases/tag/v3.5.3

3. **OpenSSH 10.7 (28.12.2026) — большой релиз с security-исправлениями.**
   В release notes: use-after-free в клиенте при включённом ControlMaster в
   нестандартном режиме `-O proxy`, Kerberos/GSSAPI-подмена тикета, обход
   RSA/SHA-1 ограничений, усиление проверки host key и др. На узле —
   **OpenSSH 9.6p1-3ubuntu13.20**; Ubuntu-changelog содержит security-блок
   CVE-2026-106552, -106553, -106582…-106586 и др., то есть дистрибутив
   переносит исправления в 9.6p1. Менять OpenSSH вручную на 10.7 не нужно;
   следить за USN.
   Источник: https://www.openssh.com/releasenotes.html

4. **systemd-cron 2.8.3–2.8.5 (23–27.12.2026) — серия security-исправлений.**
   В 2.8.3 запрещён `SHELL=` с systemd-префиксами `!+-:@` и `;` (попытка
   подставить второй ExecStart), в 2.8.4 — whitelist допустимых символов,
   в 2.8.5 — escape `CRON_BATCH_*` в `ExecStartPre=`. На узле systemd-cron
   не установлен (используется классический cron, пакет `cron`), поэтому прямого
   действия нет; важно, если будем заменять cron на systemd-cron.
   Источник: https://github.com/systemd-cron/systemd-cron/releases/tag/v2.8.5

## Ошибки и исправления

- `collect.py`/`deepread.py`: 0 недоступных источников; Samba 403 и sshguard
  timeout закрыты заменой URL на официальные man-страницы (см. выше).
- GitHub API исчерпан на 60/60 запросах; последний запрос `snapraid: releases
  HTTPError` зафиксирован в `runs/2026-12-29-weekly/errors.md`. Повторить
  `--offset 64` после сброса (01:07:43 UTC).
- `collect_releases.py` получил `--vendor-ids` для целевого сбора релизов
  новых вендоров; добавлен `tools/coverage.py` (FTS-прокси покрытия тем).
- `fullrun.py` теперь считает покрытие тем и пишет `coverage.json`, строку
  в отчёт и DASHBOARD; прогон `fullrun --limit 30` прошёл без ошибок шагов
  (recall@5 1.0 на 15 вопросах; работ 623, deepread 213).
- LightRAG с 24.12.2026 заморожен (mass ingest остановлен, D-0112, read-only
  до A/B 21.01.2027): новая книга в books/LightRAG в этом прогоне **не
  добавлялась**, RAPTOR-вставка — 0. KB пополнен отдельными утверждениями.

## Что это меняет для практики

1. **MariaDB — первоочередное обновление.** Нужно поднять MariaDB до
   **10.11.20+** (официальный репозиторий MariaDB или ожидаемый USN/пакет
   Ubuntu); до этого не выставлять 3306 наружу (сейчас только localhost),
   проверить локальных пользователей БД и ограничить доступ приложений.
   Workaround по advisory нет; откладывать опасно.
2. **rsync** — обновить, когда в Ubuntu появится пакет с исправлением
   (или использовать 3.2.9 LTS/3.5.3); daemon сейчас выключен, поэтому
   срочности меньше. Не включать `rsyncd` до исправления.
3. **OpenSSH** — не ставить upstream 10.7 поверх LTS; продолжать штатные
   security-обновления Ubuntu и сверять changelog/USN; текущий пакет уже
   содержит большой блок патчей 2026 года.
4. **systemd-cron** — если когда-либо заменим классический cron на systemd-cron, брать
   версию ≥2.8.5; на текущем узле он не установлен.
5. **Память/LightRAG:** бэкап `x1o-memory` по-прежнему не включает
   `config_storage_anchor.json` и `x1o/kv_workspace_config.json` (P-0005/P-0007);
   до исправления `maintain.py` очередной бэкап 01.01.2027 сохранит этот пробел.

Изменений в системные пакеты/конфигурации в этом прогоне не вносилось:
работа шла в `research/services`, KB и памяти по регламенту.

## Память и проверяемые предсказания

- KB: **K-1826** (MariaDB GHSA-5f8v-c933-4pq5 / MDEV-41496 и уязвимая версия на узле),
  **K-1827** (rsync CVE-2026-155834/155835 и неактивный daemon),
  **K-1828** (OpenSSH 10.7 и пакет Ubuntu 9.6p1).
- `predictions.jsonl`: добавлены **P-0006** (исправленная MariaDB в noble до
  2027-02-28) и **P-0007** (бэкап 01.01.2027 без anchor-файлов);
  P-0001…P-0005 остаются pending.
- `x1o-memory-autoloop`: запущена 29.12.2026; консолидация — 0 кандидатов,
  сообщества — 25, RAPTOR — 121 книга/0 к обработке, вставлено в LightRAG 0;
  memory-eval — recall@1 0.053, MRR 0.199, falseInjection 0.667,
  gold hit@5 0.875; бенчмарки памяти: RU recall@5 0.5 (7/14), EN 1.0 (14/14).
  Метрики памяти ухудшились относительно 27.12 (recall@1 0.182, false 0.4) —
  отдельный предмет разбора, не следствие этого прогона.
- books/LightRAG: новых книг нет из-за заморозки; прошлая сводка
  `самообучение-сервисы-сводка-22-12-2026-2ad10d` остаётся в библиотеке.

## Пробелы и что дальше

- **Покрытие тем:** 31 из 62 тем по FTS-прокси имеют <110 работ; минимум —
  fail2ban 11, luks-tpm 12, bubblewrap 17, gpu-monitoring 20, network-security 21.
  Нужны целевые источники/вендоры для этих тем (следующий заход).
- **Фонд:** 623 работы при цели 100×100; release 261, issue 12, benchmark 7.
  Добирать релизы и issue (после сброса GitHub API) и бенчмарки.
- **MariaDB:** проверять появление 10.11.20+ в Ubuntu USN; P-0006 — проверяемое
  предсказание. Это главный практический риск недели.
- **LightRAG:** до A/B 21.01.2027 книги/массовый ингест не добавлять; сводки
  хранить в `runs/` и KB.
- **Память:** `memory-eval` и бенчмарки памяти — см. блок autoloop; отдельно
  продолжать следить за recall@1 и RU-бенчем.
- Следующий плановый прогон: **вторник 05.01.2027 03:03 MSK**.
