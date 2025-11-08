# 🤖 AI для БГМК: обновлённое руководство (без санкционных сервисов)

Комплексная документация по выбору, внедрению и обучению языковых моделей для Брестского государственного музыкального колледжа (https://www.mus.brest.by/), которые доступны из Беларуси без ограничений. Материал строится вокруг трёх сценариев:

1. **Облачные сервисы из дружественных юрисдикций** – YandexGPT Cloud, Сбер GigaChat, Cloud.ru LLM.
2. **Провайдеры с нейтральной юрисдикцией** – Mistral AI (Франция), Together AI (Сингапур) при оплате через европейских / азиатских партнёров.
3. **Полностью локальное развёртывание на open-source моделях** – Llama 3.1, Qwen 2, Mistral 7B через vLLM или Ollama.

➡️ Все ссылки, тарифы и API указаны только для сервисов, которые официально работают в РБ или не подпадают под прямые ограничения. Для любых обновлений проверяйте актуальные условия провайдеров.

---

## 📚 Структура пакета

| Документ | Назначение |
|----------|------------|
| [AI_INTEGRATION_GUIDE.md](./AI_INTEGRATION_GUIDE.md) | Архитектура, стек, сравнение провайдеров, безопасность |
| [AI_IMPLEMENTATION_PLAN.md](./AI_IMPLEMENTATION_PLAN.md) | Пошаговый план внедрения на 8 недель |
| [AI_TRAINING_GUIDE.md](./AI_TRAINING_GUIDE.md) | Обучение и адаптация моделей на данных колледжа |
| [AI_COST_ANALYSIS.md](./AI_COST_ANALYSIS.md) | Стоимость облачных и локальных сценариев, ROI |

---

## 🚀 Быстрый старт для БГМК

1. **Выберите провайдера**:
   - *Default*: `YandexGPT Pro + Embeddings`. Подписка через облако Yandex (BYN/RUB), отсутствие санкционных рисков.
   - *Альтернатива*: `GigaChat Pro` (СберCloud). Требуется подтверждение ИНН, оплата в рублях.
   - *Запасной вариант*: `Llama 3.1 8B` на собственном GPU/сервере (Docker + vLLM).

2. **Архитектура** – RAG (Retrieval Augmented Generation):
   ```typescript
   {
     llm: {
       primary: 'YandexGPT Pro (completions)',
       fallback: 'Self-hosted Llama 3.1 8B (vLLM)'
     },
     embeddings: 'BGE-large-ru (self-host)',
     vectorDB: 'PostgreSQL + pgvector',
     runtime: 'Next.js + Vercel AI SDK / LangChain',
     storage: 'S3-совместимое хранилище (Yandex Object Storage либо селфхост)'
   }
   ```

3. **Минимальные требования**:
   - Node.js ≥ 18 (Next.js 14 совместим).
   - PostgreSQL 14+ с расширением `pgvector`.
   - Docker или Kubernetes для self-host LLM/embeddings.
   - Токены Yandex Cloud либо GigaChat (OAuth + API key).

4. **Запустите прототип (2 недели)**:
   - Чат-бот на Next.js c Vercel AI SDK.
   - Интеграция с YandexGPT через REST API.
   - Выгрузка FAQ/регламентов в pdf → парсинг → embeddings (BGE-large-ru).
   - Быстрая админ-панель для мониторинга диалогов.

---

## 🔑 Рекомендации под Беларусь

### Облачные модели

| Провайдер | Модель | Цена (≈) | Особенности |
|-----------|--------|----------|-------------|
| **YandexGPT** | Pro / Lite / Turbo | от 0.16 ₽ за 1К токенов | Поддержка русского, белорусского, английского; платёж в рублях/тенге; есть embeddings и классификаторы |
| **GigaChat (Сбер)** | GigaChat Pro | 2990 ₽/мес (100К ток.) | API + UI, сильный русский, поддержка длинных контекстов |
| **Cloud.ru LLM** | ruGPT-3.5 Turbo | от 0.12 ₽ за 1К токенов | Совместимо с Mistral API, размещение в РФ |
| **Mistral AI (возможен доступ)** | Mistral Large / Small | €8 / €2 за 1М токенов | Поддержка RU, оплата картами ЕС/Азии через партнёров |

> ⚠️ Перед подключением уточняйте условия оплаты и гео-ограничения. Для Мistral/Together может потребоваться юридическое лицо нерезидента.

### Локальные модели (on-premise)

| Архитектура | CAPEX / OPEX | Сложность | Комментарии |
|-------------|--------------|-----------|-------------|
| **Llama 3.1 8B (FP16) + vLLM** | Сервер с GPU 1×RTX 4090 / A6000 (≈ $2.5k–$4k) | Средняя | 15–20 ток/с на 8k контексте, хватает для приёма 500–700 запросов/день |
| **Qwen 2 7B (INT4) + Ollama** | Можно на CPU-сервере (64GB RAM) | Низкая | Быстрый старт, качество ниже, но + поддержка китайского/русского |
| **Mixtral 8x7B (INT4)** | 2×GPU 24GB (A5000) | Высокая | Существенно лучше качество, но сложнее развернуть |

### Embeddings без санкций

- BGE-large-ru / BGE-m3 – лучшие русскоязычные, доступны на Hugging Face, можно держать локально.
- YandexGPT Embeddings – в составе Yandex Cloud (0.05 ₽ / 1К токенов).
- `sentence-transformers/distiluse-base-multilingual-cased-v2` – быстрый бесплатный бэкап.

---

## 🧭 Что читать дальше

1. **[AI_INTEGRATION_GUIDE.md](./AI_INTEGRATION_GUIDE.md)** – выбрать стек и инфраструктуру.
2. **[AI_IMPLEMENTATION_PLAN.md](./AI_IMPLEMENTATION_PLAN.md)** – план работ по неделям.
3. **[AI_TRAINING_GUIDE.md](./AI_TRAINING_GUIDE.md)** – адаптация модели под данные колледжа.
4. **[AI_COST_ANALYSIS.md](./AI_COST_ANALYSIS.md)** – бюджет для руководства: облако vs on-prem.

---

## 📎 Полезные ссылки

- **Yandex Cloud** – https://cloud.yandex.ru/services/yandexgpt
- **GigaChat API** – https://developers.sber.ru/portal/products/gigachat-api
- **Cloud.ru LLM** – https://cloud.ru/products/evolution-foundation-models
- **vLLM** – https://github.com/vllm-project/vllm
- **pgvector** – https://github.com/pgvector/pgvector
- **BGE models** – https://huggingface.co/BAAI

---

## 🆘 Поддержка и SLA

| Задача | Ответственный | Комментарии |
|--------|---------------|-------------|
| Доступ к API Yandex/GigaChat | IT-отдел + бухгалтерия | Нужно юр. лицо, договор ↔️ провайдер |
| Мониторинг логов и качества | DevOps + Аналитик | Prometheus + Grafana или Yandex Monitoring |
| Обновление базы знаний | Ответственный за контент | Автоматическая синхронизация через cron |
| Безопасность и GDPR | Юрист + CISO | Проверить хранение персональных данных, логирование |

---

**Следующий шаг →** [AI_INTEGRATION_GUIDE.md](./AI_INTEGRATION_GUIDE.md)


