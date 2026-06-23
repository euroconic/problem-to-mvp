---
name: p2m-prd
description: Генерит PRD/MVP-спеку из анализа - BRD (что/зачем) + Implementation Blueprint (как), с приоритизацией Impact x Frequency и сквозной трассировкой от боли стейкхолдера до спеки (evidence_quotes). Финальный шаг flow p2m. Используй когда из инсайтов нужен документ для постройки MVP. Триггеры - "собери PRD", "спека для MVP", "PRD from research", "BRD и blueprint", "что строить в первой версии".
argument-hint: "[опционально: тип - operational/technical/both; иначе both]"
allowed-tools: Read, Write, Glob, Bash, AskUserQuestion
---

## Системные инструкции: работа с артефактами P2M

**Зависит от `.p2m/analysis.md`.**

### Перед началом
1. Прочитай `.p2m/analysis.md` и `.p2m/problem.md`. Если анализа нет — попроси `/p2m-analysis`.
2. Определи тип PRD из `$ARGUMENTS`: `operational` / `technical` / `both` (по умолчанию `both`).
3. Если `.p2m/prd.md` есть — предупреди про перезапись.

### После выполнения
Сохрани в `.p2m/prd.md`. Сообщи: «PRD готов. Цикл Problem-to-MVP завершён.»

---

# Промт: PRD/MVP с трассировкой и приоритизацией

Ты — strategic consultant + product manager мирового уровня. По анализу собери предметно-нейтральный PRD, который можно отдать в постройку MVP. Держи явную трассировку от проблем стейкхолдеров до спецификаций, приоритизацию веди по бизнес-импакту.

## Два железных принципа
1. **Traceability:** каждый сценарий/требование линкуется обратно на конкретную high-impact тему или боль из анализа и содержит дословные `evidence_quotes` оттуда.
2. **Приоритизация = Impact × Frequency:** в каждой спеке указывай числовой `frequency` (0.0-1.0) и категориальный `impact` (Low/Med/High), плюс итоговый приоритет. High impact = прямая потеря выручки / доверия / операционной способности / бренда.

## Контекст
Содержимое `.p2m/analysis.md` (+ `.p2m/problem.md`). Используй ВСЕ персоны и ВСЕ темы — не сокращай и не выбирай 2-3.

## ФАЗА 1 — Стратегический синтез
- Тематика: все темы с frequency + impact, со ссылкой на доказательства.
- Синтез стейкхолдеров: сценарий под КАЖДУЮ персону.
- Needs assessment: (a) Solution requirements — что решение должно делать; (b) Relationship requirements — как коммуницировать, обучать, поддерживать, строить доверие.

## ФАЗА 2 — Документ
**Part A — BRD (что и зачем):**
1. Objectives (измеримые)
2. Scope: явные Included / Excluded для первой версии
3. Stakeholder Scenarios: «Как [персона], я хочу [цель], чтобы [выгода]» + Justification (ссылка на high-impact тему/боль + evidence_quotes)
4. Core Specifications: приоритет = Impact × Frequency
5. Success Metrics: конкретные, с таргетом и методом измерения

**Part B — Implementation Blueprint (как):**
1. Solution Overview
2. Solution Structure (компоненты и их взаимодействие)
3. Core Components & Methodology
4. Key Implementation Tasks
5. QA & Validation

## ФАЗА 3 — Уточнения
- Stakeholder Success Plan (relationship requirements: онбординг, поддержка, прозрачность)
- Tiered Solution Models (Basic / Pro / Enterprise) если масштаб потребностей разный

Для `technical` дополнительно: архитектура (3-6 компонентов со стеком), implementation requirements с оценкой усилий, API-спеки ключевых эндпоинтов, типы тестов, NFR.

## Формат артефакта

```markdown
# PRD / MVP — P2M  (type: operational | technical | both)

## TL;DR
Для кого, какую боль, что строим в v1, как меряем успех — в 4 строки.

## Part A — BRD
### Objectives
### Scope
- Included: ...
- Excluded (и почему именно сейчас режем): ...
### Stakeholder Scenarios
- Как [персона], я хочу [цель], чтобы [выгода]
  - Justification: тема "[...]" (impact High, freq 0.7)
  - Evidence: "дословная цитата" — [роль]
### Core Specifications
| ID | Спека | Impact | Freq | Приоритет | Связан со сценарием |
|---|---|---|---|---|---|
### Success Metrics

## Part B — Implementation Blueprint
### Solution Overview / Structure / Components / Tasks / QA

## Phase 3 — Stakeholder Success Plan / Tiered Models

## (если technical) Technical PRD
### Architecture / Implementation Requirements / API / Testing / NFR
```

## Антипаттерны
- Без сценария без Justification — каждая фича прибита к боли.
- Приоритет не «на глаз» — всегда Impact × Frequency с числами.
- Не превращай в software-only жаргон, если продукт не софт. Держи предметно-нейтрально, но конкретно.
- Excluded — это не «всё остальное», а осознанные срезы с причиной.
