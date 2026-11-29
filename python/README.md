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
Перед замерами выполнялся `DISCARD ALL;`.

| Запрос | Индекс | Время до (ms) | Время после (ms) | Сканирование до - после |
|--------|--------|---------------|------------------|-------------------------|
| 1. ТОП-5 магазинов по выручке | `idx_receipts_created_at` | ~1.4 | ~1.0 | Seq Scan - Bitmap Index Scan |
| 2. RANK чеков по магазинам | `idx_receipts_created_at`, `idx_receipts_shift_id` | ~0.5 | ~0.4 | Seq Scan - Index/Bitmap |
| 3. Выручка по сотрудникам | `idx_receipts_shift_id` | ~0.4 | ~0.3 | Seq Scan - Index Scan |
| 5. Кассиры выше среднего | `idx_receipts_shift_id` | ~0.3 | ~0.3 | Seq Scan (маленькие таблицы) |
| 7. Ежедневная выручка + LAG | - | ~0.2 | ~0.2 | Seq Scan (full scan + window) |

**Дополнительная оптимизация:** использование материализованного представления `mv_daily_sales` вместо повторной тяжёлой агрегации.

```sql
REFRESH MATERIALIZED VIEW mv_daily_sales;
SELECT * FROM mv_daily_sales WHERE sale_date >= CURRENT_DATE - 30;
```


## Связь с триггерами

При обновлении цены через `update_product_price()` срабатывает триггер `trg_check_sale_price`:
- нельзя поставить цену ≤ 0
- нельзя снизить цену больше чем на 50% за один раз

При ошибке триггера Python делает ROLLBACK транзакции.
