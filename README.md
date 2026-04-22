# Тестовое задание: ASOF JOIN котировок и сделок в ClickHouse

## Контекст

В нашей торговой инфраструктуре есть две таблицы market-data в ClickHouse: `md_quotes` (топ стакана, best bid/ask) и `md_trades` (совершённые сделки). Типовая аналитическая задача — для каждой сделки определить состояние рынка на момент её совершения, то есть получить bid/ask, действовавшие непосредственно перед сделкой. Это классический ASOF JOIN «trades ← quotes», и он лежит в основе расчёта slippage, fair-price deviation, классификации агрессора и т.п.

## DDL

```sql
CREATE TABLE default.md_trades
(
    `qty` UInt64 CODEC(DoubleDelta, LZ4),
    `side` Enum8('undef' = 0, 'buy' = 1, 'sell' = 2) CODEC(LZ4),
    `price` Float64 CODEC(Gorilla, LZ4),
    `local_ts` DateTime64(9, 'UTC') CODEC(LZ4),
    `exch_ts` DateTime64(9, 'UTC') CODEC(LZ4),
    `symbol` LowCardinality(String) CODEC(LZ4),
    `source` LowCardinality(String) CODEC(LZ4),
    `seqno` UInt64 CODEC(DoubleDelta, LZ4)
)
ENGINE = MergeTree
PARTITION BY toYearWeek(local_ts)
ORDER BY (symbol, local_ts)
SETTINGS index_granularity = 8192;

CREATE TABLE default.md_quotes
(
    `bid_qty` UInt64 CODEC(DoubleDelta, LZ4),
    `ask_qty` UInt64 CODEC(DoubleDelta, LZ4),
    `bid_price` Float64 CODEC(Gorilla, LZ4),
    `ask_price` Float64 CODEC(Gorilla, LZ4),
    `local_ts` DateTime64(9, 'UTC') CODEC(LZ4),
    `exch_ts` DateTime64(9, 'UTC') CODEC(LZ4),
    `symbol` LowCardinality(String) CODEC(LZ4),
    `source` LowCardinality(String) CODEC(LZ4),
    `seqno` UInt64 CODEC(DoubleDelta, LZ4)
)
ENGINE = MergeTree
PARTITION BY toYearWeek(local_ts)
ORDER BY (symbol, local_ts)
SETTINGS index_granularity = 8192;
```

## Задание

1. **Наполните таблицы данными.** Ориентир — порядка **1 000 000 котировок** и **10 000 сделок**. Распределение, корректность bid < ask, соответствие цены сделки спреду — на ваше усмотрение; цель этого пункта — только получить рабочий датасет, на котором можно прогонять запросы. Используйте Python с `clickhouse-driver` или `clickhouse-connect`, запись делайте батчами.

2. **Напишите ASOF JOIN,** который для каждой строки из `md_trades` возвращает `symbol, local_ts, price, side, qty, bid_price, ask_price`, где `bid_price` / `ask_price` — последние по `local_ts` котировки того же `symbol` **на момент сделки или раньше**.

3. **Проанализируйте производительность запроса.** Объясните, что именно происходит под капотом на вашем датасете, и предложите минимум один способ ускорить запрос. Если пробовали несколько вариантов — приведите сравнение. Приветствуется любое обоснование, опирающееся на данные, а не на интуицию.

## Формат сдачи

Git-репозиторий (публичный или с доступом по приглашению), содержащий:

- скрипт(ы) генерации и вставки данных;
- DDL (включая исходные таблицы и любые ваши дополнительные объекты — проекции, MV и т.п.);
- SQL запроса ASOF JOIN;
- короткий `README.md` с тем, как это запустить, и с вашим анализом производительности из пункта 3.
