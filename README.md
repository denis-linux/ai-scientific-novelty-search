# algorithmic-ai

## RCP-QA/1 — AI-readable research continuation
**Статья → вопросы → ответы с доказательствами и зависимостями → checkpoint → следующая проверяемая итерация.** [Готовый пример Перельмана](https://github.com/denis-linux/ai-scientific-novelty-search/blob/main/examples/perelman-qa-checkpoint.md) · [Методология](https://github.com/denis-linux/methodology/blob/main/research-continuation-constraint-removal.md#rcp-qa1--научная-работа-как-продолжимый-вопросно-ответный-опыт-20122026) · [ALG-0018](https://github.com/denis-linux/algorithm-factory/blob/main/algorithms/ALG-0018.json). Прототип, эффективность не измерена; продолжать с P15.

**RCP/1 — продолжение незавершённой науки (приоритетный принцип Дениса, 19.12.2026).** НЕ СОЗДАВАЙ НАУЧНУЮ РАБОТУ С НУЛЯ. Найди, где наука остановилась, и продолжи её с помощью ИИ. Любая работа → все обнаруженные релевантные продолжения (приоритет — незавершённые направления и работы умерших исследователей) → последний подтверждённый результат → ИИ: следующая итерация → независимая проверка новизны и гипотезы → повтор. [Методология](https://github.com/denis-linux/methodology/blob/main/research-continuation-constraint-removal.md) · [Алгоритм](https://github.com/denis-linux/algorithm-factory/blob/main/algorithms/ALG-0018.json). Гипотеза метода, не гарантия открытия.


## ГЛАВНЫЙ МЕТОД / PRIMARY THESIS GENERATOR — RCG/1
**Сначала комбинируй 200+ готовых исследований, затем отбирай по новизне, собственному вкладу и требованиям степени.** [Основной метод](PRIMARY-THESIS-GENERATOR.md) · [ALG-0089](https://github.com/denis-linux/algorithm-factory/blob/main/algorithms/ALG-0089.json). Применять по умолчанию для генерации тем магистерских, кандидатских и докторских работ; статус seed_unvalidated.
AI that traces concepts back to their origins and turns documented steps into reusable algorithms and research methods.

## CDMM/1 — cross-domain mechanism matching
Research seed: find a dissertation or paper with a documented unresolved question, verify subsequent work, decompose the failed functional steps, remove domain terms, search for successful equivalents in other disciplines and abstraction layers, map constraints, check existing transfers, test minimal adaptation. Use [CDMM/1](https://github.com/denis-linux/methodology/blob/main/cross-domain-optimization.md), [ALG-0036](https://github.com/denis-linux/algorithm-factory/blob/main/algorithms/ALG-0036.json) and [ALG-0018](https://github.com/denis-linux/algorithm-factory/blob/main/algorithms/ALG-0018.json). No claim that all systems are identical or that transfer guarantees novelty. Proposed; implementation and experiment pending.

## PMBI/1 — parameter-matched baseline first
Find an existing runnable architecture matching the target functions, hardware and constraints before generating a new design. Reproduce pinned upstream, diagnose measured gaps, reuse available fixes, implement only missing mechanisms, and verify novelty independently. [Method](https://github.com/denis-linux/methodology/blob/main/scientific-novelty-methodology.md) · [ALG-0018](https://github.com/denis-linux/algorithm-factory/blob/main/algorithms/ALG-0018.json). Proposed, not measured.
