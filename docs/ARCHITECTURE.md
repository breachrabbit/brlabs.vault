# BR Labs.vault Architecture

## Core идея

Vault = execution layer

Agents think → Vault acts → Memory remembers

---

## Компоненты

### vault-core
- локальный execution engine
- backup / restore / verify

### vault-head (future)
- control plane

### vault-node (future)
- execution nodes

---

## Execution Flow

CLI → Command → Executor → Module → Result

---

## Структура

cmd/vault
core/
  executor/
  backup/
  restore/
  verify/
models/
storage/
utils/
