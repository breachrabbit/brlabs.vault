# BR Labs.vault — Codex старт

## Контекст

Мы эволюционируем существующий проект `br-cli` в новый инструмент:

→ BR Labs.vault

Важно:
- br-cli содержит рабочую логику (backup и т.д.)
- её НЕЛЬЗЯ терять
- её нужно ПЕРЕНЕСТИ и РЕФАКТОРИТЬ

---

## Задача

Используя код из br-cli:

1. Найти существующую логику:
   - backup
   - архивирование
   - utils

2. Перенести её в новую архитектуру:
   - core/backup
   - core/restore (если есть)
   - utils

3. НЕ переписывать без причины
4. Сначала перенос, потом улучшения

---

## Архитектура

Flow:
CLI → Command → Executor → Module → Result

---

## Ограничения (ВАЖНО)

НЕ делать:
- S3
- API
- distributed system
- health checks

ТОЛЬКО:
- backup site
- restore site
- verify

---

## Цель

Получить работающий CLI:

vault backup site <path>
vault restore site <id>
vault verify <id>

---

## Подход

1. Analyze br-cli
2. Extract logic
3. Move into core
4. Add executor
5. Wire CLI

Без усложнений.
