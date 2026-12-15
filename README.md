# Лабораторная работа 5. Pandas и Apache Arrow

Автор: Парамонов Даниил Дмитриевич  
Институт: ИПИТ  
Группа: 1521741  
Курс: 3

## Что внутри

* lab5_arrow.ipynb: ноутбук с выполненными задачами 1 по 9 и результатами запуска
* requirements.txt: список библиотек

## Задачи

1. Память и скорость groupby: NumPy object и типы Arrow
2. int64[pyarrow], ArrowDtype и string[pyarrow], чтение Parquet с dtype_backend
3. PyArrow Table, to_pandas с types_mapper, данные из формата IPC
4. Чтение CSV с бэкендом PyArrow и оценка памяти
5. Arrow Table: фильтрация, group_by, возврат в pandas
6. Партиционированный Parquet и pyarrow.dataset
7. Dask: ленивые вычисления и сравнение с pandas
8. Modin на движке Ray, обработка данных больше объектного хранилища
9. Сравнение трёх вариантов: pandas, pandas с Arrow, Dask с Arrow

## Запуск

```
pip install -r requirements.txt
jupyter notebook lab5_arrow.ipynb
```

Modin работает только с pandas 2.3.x, поэтому версия pandas в requirements.txt зафиксирована.
Данные создаются самим ноутбуком в папке output. Время и память зависят от компьютера.
