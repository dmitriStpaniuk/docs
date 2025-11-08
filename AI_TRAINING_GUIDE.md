# AI Training Guide (адаптация моделей без санкций)

> Цель документа – показать, как адаптировать доступные LLM под задачи Брестского государственного музыкального колледжа (БГМК), не полагаясь на сервисы OpenAI. Основной упор – на fine-tuning и инструкционное обучение open-source моделей (Llama 3.1, Qwen 2) и кастомизацию облачных провайдеров YandexGPT / GigaChat.

## 1. Когда нужна кастомизация

| Сценарий | Достаточно RAG | Нужен fine-tuning / LoRA |
|----------|----------------|-------------------------|
| Ответы по статичным документам (FAQ, регламенты) | ✅ |  |
| Диалог в стиле бренда, мягкий тон | ⚠️ (prompt engineering) |  |
| Сложные консультации (учебные планы, индивидуальные траектории) | ⚠️ | ✅ |
| Классификация обращений, маршрутизация |  | ✅ (тонкие модели) |
| Генерация писем, отчётов со стилем колледжа | ⚠️ | ✅ |

## 2. Датасет

- **Формат**: JSONL или Parquet.
- **Структура примера**:
```json
{
  "instruction": "Ответь абитуриенту на вопрос про проходной балл на специальность оркестровые инструменты",
  "input": "Проходной балл оркестровые инструменты 2024",
  "output": "В 2024 году проходной балл составил 226. Подробности: ..."
}
```
- **Объём**: 500–800 качественных примеров хватит для LoRA на Llama 8B.
- **Источник**: История обращений, FAQ, материалы преподавателей. Обязательно очистить ПДн.

## 3. Вариант A – облачные тюнниги

### 3.1 YandexGPT Fine-tuning (beta)
- Поддерживается для моделей `general:latest` и `general:lite` (программа предпросмотра).
- Этапы:
  1. Обратиться в поддержку Yandex Cloud → запросить доступ к fine-tune API.
  2. Подготовить датасет в формате CSV/JSONL.
  3. Запустить задачу через CLI:
     ```bash
     yc ai foundation-model fine-tune create \
       --folder-id <FOLDER_ID> \
       --model-id general:latest \
       --data-file s3://bucket/dataset.jsonl \
       --spec '{"epochs":3,"lr":1e-5}'
     ```
  4. После завершения модель будет доступна как `general-tuned:<ID>`.
- Стоимость (на ноябрь 2025): ~1500 ₽ за 1 Мбайт данных + инференс по обычным тарифам.

### 3.2 GigaChat Adapter
- Есть режим *Adapter Training* (LoRA) через платформу Сбер AI.
- Минимум 100 примеров, загрузка через UI.
- Стоимость: 4990 ₽ за запуск + тариф `Pro`.
- Выдаёт endpoint `gigachat-Pro-tuned`.

> ⚠️ Облачные тюннинги находятся в бете. Проверяйте актуальные ограничения и SLA.

## 4. Вариант B – локальная адаптация (рекомендуется)

### 4.1 Стек
- `vLLM` или `text-generation-inference` (выполнение модели).
- `peft`, `bitsandbytes` (LoRA, QLoRA).
- `transformers >= 4.42`.

### 4.2 Пример QLoRA для Llama 3.1 8B
```python
from datasets import load_dataset
from transformers import AutoTokenizer, AutoModelForCausalLM
from peft import LoraConfig, get_peft_model
from trl import SFTTrainer

tokenizer = AutoTokenizer.from_pretrained('meta-llama/Meta-Llama-3.1-8B-Instruct')
model = AutoModelForCausalLM.from_pretrained(
    'meta-llama/Meta-Llama-3.1-8B-Instruct',
    load_in_4bit=True,
    device_map='auto'
)

dataset = load_dataset('json', data_files='bgmk_instructions.jsonl')['train']

lora_config = LoraConfig(
    r=64,
    lora_alpha=16,
    target_modules=['q_proj', 'k_proj', 'v_proj', 'o_proj'],
    lora_dropout=0.05
)

model = get_peft_model(model, lora_config)

trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    max_seq_length=2048,
    packing=True,
    num_train_epochs=3,
    per_device_train_batch_size=2,
    gradient_accumulation_steps=8,
    learning_rate=1e-4,
)

trainer.train()
model.save_pretrained('./llama3-bgmk-lora')
```

### 4.3 Инференс с LoRA
```python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base = AutoModelForCausalLM.from_pretrained('meta-llama/Meta-Llama-3.1-8B-Instruct', device_map='auto')
model = PeftModel.from_pretrained(base, './llama3-bgmk-lora')
tokenizer = AutoTokenizer.from_pretrained('meta-llama/Meta-Llama-3.1-8B-Instruct')

prompt = 'Ответь абитуриенту, какие документы нужны для поступления на дирижёрско-хоровое отделение.'
inputs = tokenizer(prompt, return_tensors='pt').to('cuda')
outputs = model.generate(**inputs, max_new_tokens=256)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

### 4.4 Аппаратные требования
- GPU 1×A100 40GB или 2×RTX 4090 (можно арендовать в Selectel, beCloud, VK Cloud).
- 64GB RAM, 1 TB SSD.
- Время обучения 3 эпохи (~2 часа на 8B при QLoRA).

## 5. Embeddings и классификаторы

- Используйте `BGE-large-ru` или `BGE-m3` (есть INT4/INT8 квантования).
- Для классификации обращений – `rubert-base-cased` + небольшие датасеты (100 примеров).
- Тренируйте с `setfit` (few-shot) или `sklearn` + TF-IDF.

## 6. Оценка качества

| Метрика | Что мерим | Инструменты |
|---------|-----------|-------------|
| Exact Match / F1 | QA ответы | `ragas`, `deepeval` |
| Toxicity / Safety | Тон ответов | `rusentiment`, `detoxify` |
| Latency | Инференс | Prometheus / k6 |
| Пользовательская оценка | CSAT | Форма обратной связи |

Поддерживайте тестовый набор (минимум 150 вопросов) и прогоняйте после каждого тюннинга.

## 7. Практики эксплуатации

- Храните LoRA веса в приватном Git LFS или MinIO, версионируйте.
- Настройте автообновление индекса: сигнал из ETL → пересчёт embeddings.
- Для генерации новых примеров используйте self-play: LLM → человек проверяет → добавляет в датасет.
- Раз в квартал пересматривайте качество и стоимость (см. cost analysis).

---

**Следующий документ →** [AI_COST_ANALYSIS.md](./AI_COST_ANALYSIS.md)
