# Домашнє завдання: Apache Airflow DAG

## Опис виконання

У межах домашнього завдання було реалізовано DAG в Apache Airflow для роботи з
MySQL.

### Реалізовано:

- створення таблиці `daryna_lysenko.medal_statistics`
- випадковий вибір одного з трьох типів медалі: `Gold`, `Silver`, `Bronze`
- розгалуження виконання за допомогою `BranchPythonOperator`
- підрахунок кількості записів у таблиці `olympic_dataset.athlete_event_results`
  залежно від обраної медалі
- запис результату в таблицю MySQL
- затримку виконання через `PythonOperator`
- перевірку через `SqlSensor`, що останній запис у таблиці не старший за 30
  секунд

### Результат

DAG був успішно виконаний, записи були додані до таблиці, а перевірка через
сенсор пройшла успішно.

## Скріншоти

### Таблиця з даними

![Таблиця](images/table.png)

### Airflow Graph View

![Airflow Graph](images/airflow_graph.png)

### Failed sensor

![Delay 35 Logs](images/delay_35_log.png)
