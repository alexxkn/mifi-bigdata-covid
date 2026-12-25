# Эпидемиологический мониторинг COVID-19 по метаданным рентгеновских снимков

Анализ находится в ноутбуке Мониторинг_COVID_Кочкин.ipynb, презентация на 3 слайда — в файле Презентация_Кочкин.pdf. Исходные данные лежат в data/metadata.csv, это файл метаданных из репозитория https://github.com/ieee8023/covid-chestxray-dataset.

Для запуска нужны Python 3.12 и Java 17 или новее: PySpark 4 запускает Spark в JVM. Проверялось на Java 25.

Перед первым запуском устанавливаем библиотеки:

```bash
pip install -r requirements.txt
```

Версии закреплены те, на которых выполнялся ноутбук. pandas взят второй версии, потому что PySpark 4.3 ещё не полностью поддерживает pandas 3.

Если файла data/metadata.csv нет, скачиваем его:

```bash
mkdir -p data
curl -L -o data/metadata.csv https://raw.githubusercontent.com/ieee8023/covid-chestxray-dataset/master/metadata.csv
```

Запуск:

```bash
jupyter notebook Мониторинг_COVID_Кочкин.ipynb
```

Ноутбук выполняется сверху вниз целиком, Spark работает в локальном режиме. При выполнении создаётся каталог output с результатами в формате Parquet:

- output/xray_clean.parquet — очищенная таблица исследований, разбитая на каталоги по группе диагноза;
- output/xray_covid_frontal.parquet — фронтальные рентгеновские снимки с COVID-19 и нормой и с известным возрастом.
