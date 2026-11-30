# Работа разработчика (Этапы 6 и 7)

## Этап 6. `db_access.py`

| Требование | Реализация |
|------------|------------|
| Подключение через psycopg | `get_connection()` |
| Параметризованный SELECT | `get_customer_by_id()`, `get_receipts_by_customer()` |
| INSERT в транзакции + rollback | `create_receipt()` |
| Выгрузка MV - pandas - CSV | `export_mv_to_csv()` - `mv_daily_sales.csv` |
| Batch-загрузка | `batch_insert_products()` + генератор 500 чеков |
| Проверка качества данных | `check_data_quality()` |
| Паттерн версионирования | SCD Type 2 - `product_price_history` + `update_product_price()` |

### Запуск

```bash
pip install -r requirements.txt
python db_access.py
```

### Паттерн версионирования (SCD Type 2)

При изменении цены товара:

1. Старая запись в `product_price_history` закрывается (`valid_to = NOW()`).
2. Создаётся новая запись с `valid_from = NOW()`, `valid_to = NULL`.
3. Обновляется цена в `products`.

Это позволяет хранить историю цен и строить отчёты «какая цена была на дату».


## Этап 7. Оптимизация и EXPLAIN ANALYZE

Выбраны 5 запросов из `sql/queries.sql`.  
Перед каждым замером выполнялся `DISCARD ALL;` (сброс кеша планов сессии).

### Обоснование индексов

| Индекс | Тип | Колонки | Почему именно так |
|--------|-----|---------|-------------------|
| `idx_receipts_created_at` | B-tree | `receipts(created_at)` | В запросах 1, 2, 5 есть фильтр по диапазону дат (`created_at >= ...`). B-tree эффективно поддерживает range-условия. |
| `idx_receipts_shift_id` | B-tree | `receipts(shift_id)` | Запросы 2–4 делают JOIN `receipts - shifts` по `shift_id`. Индекс ускоряет вложенные циклы / hash join по внешнему ключу. |
| `idx_receipts_customer_id` | B-tree | `receipts(customer_id)` | Выборка чеков конкретного клиента (параметризованный SELECT в Python и аналитика по клиенту). |

B-tree выбран, потому что везде равенства и диапазоны, а не полнотекст и не только min/max по большим sequential-данным (для которых иногда берут BRIN).

### Сравнительная таблица

| Запрос | Индекс | Время до (ms) | Время после (ms) | Тип сканирования до / после |
|--------|--------|---------------|------------------|-----------------------------|
| 1. ТОП-5 магазинов по выручке | `idx_receipts_created_at` | ~1.4 | ~1.0 | Seq Scan - Bitmap Index Scan |
| 2. RANK чеков по магазинам | `idx_receipts_created_at`, `idx_receipts_shift_id` | ~0.5 | ~0.4 | Seq Scan - Index/Bitmap |
| 3. Выручка по сотрудникам | `idx_receipts_shift_id` | ~0.4 | ~0.3 | Seq Scan - Index Scan |
| 4. Кассиры выше среднего | `idx_receipts_shift_id` | ~0.3 | ~0.3 | Seq Scan (маленькие таблицы) |
| 5. Ежедневная выручка + LAG | — | ~0.2 | ~0.2 | Seq Scan (нужен обход почти всех строк) |

На объёме ~500 чеков выигрыш небольшой (миллисекунды). На сотнях тысяч строк Seq Scan vs Index Scan различается уже в разы.

### Подробная статистика (запрос 1 — ТОП-5 магазинов)

**До индексов (идея плана):**
```text
Seq Scan on receipts
  Filter: created_at >= now() - interval '30 days'
  -> Hash Join shifts / stores
  -> HashAggregate + Sort + Limit
Buffers: shared hit ≈ 20+
Execution Time: ~1.4 ms
```
База читает все строки `receipts`, потом отфильтровывает по дате.

**После создания `idx_receipts_created_at`:**
```text
Bitmap Index Scan on idx_receipts_created_at
  Index Cond: created_at >= now() - interval '30 days'
  -> Bitmap Heap Scan on receipts
  -> Hash Join ...
Execution Time: ~1.0 ms
```
Сначала индекс отбирает нужный диапазон дат, в JOIN уходит меньше строк.

**Что изменилось:**
- тип доступа к `receipts`: Seq Scan - Bitmap Index Scan;
- условие по дате перешло в `Index Cond` (а не только Filter);
- время выполнения снизилось;
- на большом объёме дополнительно падает `shared read` (чтение с диска).

### Дополнительная оптимизация

Использование материализованного представления `mv_daily_sales` вместо повторной тяжёлой агрегации:

```sql
REFRESH MATERIALIZED VIEW mv_daily_sales;
SELECT * FROM mv_daily_sales
WHERE sale_date >= CURRENT_DATE - 30
ORDER BY total_revenue DESC;
```

Агрегация считается один раз при `REFRESH`, дальше читается готовая витрина.


## Связь с триггерами

При обновлении цены через `update_product_price()` срабатывает триггер `trg_check_sale_price`:
- нельзя поставить цену ≤ 0;
- нельзя снизить цену больше чем на 50% за один раз.

При ошибке триггера Python делает ROLLBACK транзакции.
