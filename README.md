# Парсер уязвимостей БДУ

Сопоставляет уязвимости из БДУ с типами CWE и сценариями CAPEC, оценивает
вероятность атаки и складывает результат в XLSX.

## Что внутри

| Файл | Что делает |
|---|---|
| `BDU_parser.py` | разбирает отчёт сканера и выгрузку БДУ |
| `CWE_parser.py` | связывает уязвимости с CWE и CAPEC, группирует по вероятности |
| `CAPEC_parser.py` | вытаскивает CAPEC и убирает дубли |
| `CAPEC_translation.py` | переводит описания CAPEC на русский |
| `GUI.py` | Tkinter-лаунчер для трёх парсеров |

## Входные данные

В репозитории данных нет — они слишком большие. Положите рядом со скриптами
два файла:

```
vullist.xlsx                                 выгрузка БДУ (около 18 МБ)
ScanOval_Report_26_02_2025_....html          отчёт сканера ScanOVAL
```

`vullist.xlsx` выгружается с сайта БДУ (bdu.fstec.ru), отчёт — из сканера
уязвимостей. Имя HTML-файла задано в `BDU_parser.py` в переменной `html_file`;
если ваш отчёт называется иначе, поправьте её.

## Требования

Python 3.10+.

```bash
pip install pandas openpyxl beautifulsoup4 requests
```

## Как запустить

Порядок важен — каждый следующий скрипт читает результат предыдущего:

```bash
python BDU_parser.py          # vullist.xlsx + отчёт  -> output.xlsx
python CWE_parser.py          # output.xlsx           -> threat_level.xlsx
python CAPEC_parser.py        # output.xlsx           -> capec_results.xlsx
python CAPEC_translation.py   # capec_results.xlsx    -> capec_results_translated.xlsx
```

Или через интерфейс:

```bash
python GUI.py
```

## Примечания

Результаты (`output.xlsx`, `threat_level.xlsx`, `capec_results.xlsx`,
`capec_results_translated.xlsx`) создаются при запуске и в git не попадают.

Парсеры ходят на `cwe.mitre.org` и `capec.mitre.org`, поэтому нужен интернет.
Ответы кешируются в памяти в пределах одного запуска — повторный прогон по тем
же CWE работает быстрее.

Ячейки с несколькими CWE через запятую разбиваются на отдельные строки, а CAPEC
дедуплицируются: в таблице каждая связка встречается один раз.
