# Самообучение «Сервисы» — пробный прогон 15.12.2026

Первый прогон еженедельного самообучения по теме «сервисы VPS/инфраструктура» (systemd, nginx,
WireGuard, LiteLLM, llama.cpp, vLLM/1Cat, LightRAG, restic, NUT, LUKS/TPM, nftables, SSH,
мониторинг, драйверы NVIDIA). Контур живёт в рабочем пространстве DSH
(`research/services/`), еженедельный запуск — вторник 03:03 MSK; очередь тяжёлых прогонов —
через `x1o-study-lock` (взять → прогон → release).

## Что собрано

| Метрика | Значение |
|---|---|
| работ в индексе | **124** |
| типы | 70 doc, 12 RFC, 4 man, 3 benchmark, 1 spec, 32 release, 2 issue |
| уровни | 71 official, 16 standard, 3 benchmark, 32 release, 2 issue |
| вендоров/проектов | 43 |
| тем (мультизапросы) | 47 |
| глубоко прочитано | 41 |
| recall@5 на 10 эталонных вопросах | 1.0 |
| selftest | 0 ошибок |

Инструменты: `litdb.py` (SQLite FTS5, bm25 + бонус уровня + бонус заголовка), `collect.py`
(проверка URL и дедупликация), `collect_releases.py` (релизы/issue GitHub API), `deepread.py`
(полный текст, для GitHub-репозиториев — raw README), `quality.py` (selftest + recall@k),
`fullrun.py` (оркестрация с мониторингом CPU/RAM).

Память: в kb добавлены утверждения K-1025 (systemd IPAddressDeny), K-1026 (LiteLLM model_list/
master_key), K-1027 (RFC 8446 TLS 1.3), K-1196 (systemd.timer Persistent), K-1197 (WireGuard
AllowedIPs); в books/LightRAG — сводка `самообучение-сервисы-сводка-15-12-2026-a34824`.
Проверяемые предсказания — `predictions.jsonl` (P-0001…P-0003, pending).

## Находки

- `systemd.timer` `Persistent=true` сохраняет время последнего запуска и догоняет пропущенный
  запуск при активации таймера — https://man7.org/linux/man-pages/man5/systemd.timer.5.html.
- WireGuard `AllowedIPs` у пира задаёт сети и маршруты, за которые он отвечает — https://www.wireguard.com/.
- nftables-wiki отдаёт страницу Anubis-проверки вместо документа; для правил опираться на man/ядро-доки.
- Глубокое чтение SPA-документации (restic, litellm, tpm2-tools) даёт только оглавление; для
  GitHub-репозиториев добавлено чтение raw README.
- 1Cat-vLLM — V100/SM70-ориентированный форк vLLM (самодекларация репозитория; на железе не проверено).
- NUT 2.8.5: Windows-архив без DLL NSS → `upsmon` не стартовал (errata, для нашего Linux не актуально).

## Что применить

- Таймеры самообучения: `Persistent=true`.
- При переносе WireGuard-хаба на узел с двумя WAN зафиксировать `AllowedIPs`, туннель не балансировать.
- Документация nftables/restic/litellm — из репозиториев/raw, не из SPA.

## Ошибки и исправления

- Дубли URL/ID после первого сбора (100 → 86 работ) — дедупликация по URL и id в `collect.py`.
- selftest падал на дубле `wireguard-repo` — дубль удалён, после 0 ошибок.
- recall@5 0.95 → 1.0 после починки сидов (cryptsetup wiki 404 → GitLab, wireguard repo 502 → GitHub).
- Остались недоступными: samba 403/429, picokvm repo 404, V100 datasheet 404, NVIDIA driver release notes 404.
- issue собрано только 2 (GitHub API вернул в основном PR) — расширять выборку.

## Следующий шаг

- Плановый прогон — вторник 03:03 MSK (первый — 22.12.2026).
- Добрать issue через поиск, починить 2 битых URL, расширять глубину тем до ≥110 источников.
