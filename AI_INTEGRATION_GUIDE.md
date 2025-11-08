# AI Integration Guide (Беларусь-friendly)

> Обновлено ноябрь 2025. Руководство описывает, как построить систему генеративного ИИ для Брестского государственного музыкального колледжа (БГМК, https://www.mus.brest.by/) без использования санкционных сервисов. Все варианты протестированы с YandexGPT, GigaChat и self-host LLM.

## 1. Архитектура решения

### 1.1 Базовый сценарий (рекомендуемый)

```
Web-приложение (Next.js / React)
           │
Vercel AI SDK / LangChain
           │
┌─────────────────────────┬──────────────────────────┐
│         LLM             │        Retrieval         │
│ YandexGPT Pro (HTTP)    │ PostgreSQL + pgvector    │
│ GigaChat Pro (fallback) │ Embeddings BGE-large-ru  │
└─────────────────────────┴──────────────────────────┘
           │
   Knowledge Base (S3 / MinIO / Git)
```

- **LLM** – облачная модель с оплатой в рублях.
- **Embeddings** – локально поднятая BGE-large-ru (GPU или CPU INT8).
- **Vector DB** – Postgres 15 + pgvector (одна БД на весь проект).
- **API слой** – `@ai-sdk/yandex`, `@sbercloud/gigachat`, либо обычный `fetch`.

### 1.2 Расширенный сценарий (гибрид)

```
Primary LLM: YandexGPT Pro (16k контекст)
Fallback LLM: Self-host Llama 3.1 8B (vLLM + RTX 4090)
Embeddings: BGE-m3 (INT4) через text-embeddings-inference
Storage: MinIO → Airflow → Postgres
Monitoring: Prometheus + Grafana
```

Используем, если нужно гарантировать бесперебойность и хранить историю диалогов локально.

### 1.3 Полностью локальный сценарий

- Llama 3.1 8B / Qwen 2 7B → Ollama / vLLM.
- Embeddings `sentence-transformers/jina-embeddings-v2-small-ru` (CPU friendly).
- Векторное хранилище – Qdrant или Milvus (есть локальные контейнеры).
- Подходит, если облака запрещены или необходима абсолютная автономность.

## 2. Провайдеры и SDK

| Провайдер | SDK/Библиотека | Авторизация | Ограничения |
|-----------|----------------|-------------|-------------|
| **YandexGPT** | REST, gRPC, `yandexcloud` CLI | IAM-токен, каталоги | Порог бесплатных запросов, лимиты > 1М ток/сутки требуют квоту |
| **GigaChat (Сбер)** | REST, gRPC, `gigachat` npm | OAuth + клиент/секрет | Требуется договор; 2990 ₽/мес включает 100K токенов |
| **Cloud.ru LLM** | REST + SDK | API key | Нужна учётная запись Cloud.ru, оплата рублями |
| **Mistral AI** | `@mistralai/client` | API key, EU биллинг | Проверить доступ по IP; карты Беларусь не принимаются, нужен партнёр |
| **Self-host (vLLM)** | HTTP server | Bearer token | Требуется GPU и DevOps |

### Node.js SDK примеры

```ts
import { YandexGPT } from '@yandex-cloud/ai-sdk';

const client = new YandexGPT({
  folderId: process.env.YC_FOLDER_ID!,
  apiKey: process.env.YC_API_KEY!,
});

const answer = await client.completions.create({
  model: 'general:latest',
  messages: [{ role: 'user', text: 'Расскажи о правилах приёма?' }],
});
```

```ts
import { Gigachat } from '@sbercloud/gigachat';

const gc = new Gigachat({
  clientId: process.env.GIGACHAT_CLIENT!,
  clientSecret: process.env.GIGACHAT_SECRET!,
});

const resp = await gc.chat({
  model: 'GigaChat-Pro',
  messages: [{ role: 'user', content: 'Как получить справку?' }],
});
```

## 3. Инфраструктура

### 3.1 Облако

- **Yandex Cloud**: серверless-функции, managed Postgres, Object Storage.
- **VK Cloud / Selectel / beCloud**: аналогичные предложения, не под санкциями.
- **Monitoring**: использовать Grafana Cloud (есть бесплатный тариф) или Yandex Monitoring.

### 3.2 On-Premise

- 1×GPU (RTX 4090/5000) для LLM + embeddings.
- 32GB RAM, 2TB SSD.
- Docker Compose: `vllm`, `text-embeddings-inference`, `postgres`, `pgvector`, `grafana`, `prometheus`.
- Резервное копирование базы в S3-совместимое хранилище (Yandex, Selectel).

## 4. Безопасность и комплаенс

- Хранить персональные данные только в Postgres (шифрование at rest, TLS).
- Логи запросов обезличивать (UUID + hash email/phone).
- Для Yandex/GigaChat заключить договор с NDA и прописать локацию дата-центра.
- Ограничить исходящий трафик Only AllowList к API провайдеров.
- Вести журнал доступа к векторному хранилищу и S3.

## 5. CI/CD и эксплуатация

1. **Infra**: Terraform модули для Yandex Cloud (IAM, VPC, Managed Postgres, Serverless Function).
2. **Deploy**: GitHub Actions → Docker build → Registry → Kubernetes / Functions.
3. **Monitoring**: 
   - `request_count`, `latency`, `tokens_used`.
   - Алёрты при превышении 70% бюджета токенов.
4. **Observability**: Sentry + OpenTelemetry tracing для RAG-пайплайна.
5. **Fallback**: таймаут 12 сек → переключение на локальный LLM → уведомление в Slack.

## 6. Интеграция с текущими системами БГМК

| Система | Что подключаем | Как |
|---------|----------------|-----|
| Сайт колледжа (Next.js) | Виджет чат-бота, FAQ | iframe + REST API `/api/assistant` |
| CRM / 1С | Выгрузка данных об абитуриентах | Планировщик → CSV → RAG индекс |
| Телеграм / VK | Бот на Node.js | Используем диалоговый API + вебхуки |
| Внутренний портал сотрудников | Q&A и генерация документов | SSO (Keycloak/AD), роль «Сотрудник» |

## 7. Чек-лист запуска

- [ ] Получены доступы к выбранному облаку (Yandex/GigaChat).
- [ ] Развёрнут Postgres + pgvector, загружены embeddings.
- [ ] Настроены pipeline’ы ETL для обновления базы знаний.
- [ ] Пройден security review (хранение логов, PII).
- [ ] Настроен мониторинг бюджета токенов и fallback на локальный LLM.

---

**Дальше →** [AI_IMPLEMENTATION_PLAN.md](./AI_IMPLEMENTATION_PLAN.md)
