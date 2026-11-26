# Кристина Шишигина

**Анализ данных · Автоматизация отчётности · Проектирование информационных систем**

Перевожу задачи предметной области в требования, пользовательские сценарии и модели данных. Соединяю анализ процессов с техническим пониманием системы и работой с продуктовыми метриками.

[Telegram][telegram] · [Email][email] · [Интерактивный дашборд][dashboard] · [Презентация-портфолио][portfolio]

## Обо мне

Работаю с SQL, PostgreSQL, Power BI и Python. Подготавливаю и проверяю данные, создаю отчёты, описываю требования и модели данных. На стажировке в Яндекс Музыке разрабатывала пользовательскую функциональность и аналитические события.

В портфолио — анализ 2,075 млн наблюдений энергопотребления на Python, воспроизводимый SQL-кейс на PostgreSQL, отчёты Power BI и дипломная система «Аура». В каждом кейсе указаны задача, данные, выполненная работа и ограничения выводов.

Дополнительно в учебных проектах Power BI работаю с данными Excel, веб-таблиц и OData: подготавливаю и проверяю их в Power Query, настраиваю связи таблиц и использую меры DAX. В [портфолио Power BI](https://github.com/KristinaShishigina00/power-bi-portfolio) представлены анализ заказов Northwind, продаж и прибыли Financials и прототип сравнения интернет-магазинов. Для каждого кейса доступны PBIX, PDF-превью и описание показателей и ограничений.

## Компетенции и инструменты

| Направление | С чем работаю | Пример в портфолио |
| --- | --- | --- |
| Требования | Анализ предметной области, декомпозиция, функциональные требования, бизнес-правила | [Спецификация][requirements] · [Бизнес-правила][business-rules] |
| Процессы и сценарии | AS-IS / TO-BE, IDEF0, UML, BPMN, CJM | [Процессы, IDEF0 и UML-сценарии «Ауры»][processes] |
| SQL и моделирование | PostgreSQL, JOIN, CTE, оконные функции, целостность данных, EXPLAIN | [SQL-кейс](https://github.com/KristinaShishigina00/postgresql-analytics) · [Модель данных системы][aura-model] |
| BI и отчётность | Power BI, Power Query, DAX, подготовка данных, продуктовые метрики | [Метрики][metrics] · [24 меры DAX][dax] |
| Python и качество данных | pandas, NumPy, агрегаты, корреляции, проверка пропусков, параллельная обработка | [Энергопотребление](https://github.com/KristinaShishigina00/python-energy-analysis) · [Исследование данных](https://github.com/Krishigina/ml2-mushrooms-classification) |

## Проекты

### Python · Анализ энергопотребления

[![Профиль энергопотребления и сравнение времени обработки](https://raw.githubusercontent.com/KristinaShishigina00/python-energy-analysis/main/analysis.png)](https://github.com/KristinaShishigina00/python-energy-analysis)

Обработала **2 075 259 минутных наблюдений**: учла пропуски, рассчитала средние профили по часам и месяцам, корреляции и доли измеряемых групп оборудования. Реализовала параллельную обработку и независимую проверку через pandas.

В сохранённом запуске четыре процесса дали ускорение **2,84 раза** при совпадении агрегатов с последовательной программой. Данные относятся к одному домохозяйству; время зависит от компьютера, корреляции не устанавливают причинность.

**[Код, результаты и инструкция запуска →](https://github.com/KristinaShishigina00/python-energy-analysis)**

Дополнительная практика Python: [исследование качества данных и классификация](https://github.com/Krishigina/ml2-mushrooms-classification) — 61 069 записей, проверка типов и пропусков, 146 выявленных дубликатов, визуализация распределений.

### PostgreSQL · Анализ авиабронирований

**[Схема, SQL-запросы и контрольные результаты →](https://github.com/KristinaShishigina00/postgresql-analytics)**

Кейс на основе учебных работ: продажи по направлениям, месячная динамика с `LAG`, проверка посадочных талонов и классов обслуживания, доля проданных мест. Используются JOIN, CTE, оконные функции, SQL-функция и EXPLAIN. Запросы проверяются на компактном синтетическом наборе; отдельно описаны детализация строк и ограничения показателей.

### AURA · Аналитика пользовательского пути в Power BI

**Бизнес-вопрос:** на каких этапах пользователи прекращают подбор, какие рекомендации добавляют в уход и какие изменения продукта стоит проверить?

[![Обзор продукта в Power BI: показатели и динамика пользовательского пути][powerbi-preview]][dashboard]

**[Открыть интерактивный дашборд →][dashboard]** · [Репозиторий][powerbi-repo] · [Скачать PBIX][pbix] · [Аналитический отчёт PDF][report-pdf]

В проекте определены KPI, подготовлена семантическая модель и реализованы 24 меры DAX. Пять страниц отчёта — «Обзор», «Пользователи», «Рекомендации», «Каталог» и «Воронка» — позволяют сравнивать периоды и сегменты, исследовать просмотры, добавления продуктов и сохранение ухода.

**Масштаб демонстрационного набора:** 8 000 пользователей, 120 продуктов, 60 000 рекомендаций; семь исходных CSV. На этих данных до заполнения профиля теряются 18,9% пользователей. Это основание для гипотезы об упрощении анкеты и исследования причин отказа.

Данные синтетические; выводы иллюстрируют метод анализа. Добавление продукта в уход не означает покупку, а улучшение бизнес-показателей после внедрения здесь не измерялось. Интерактивная версия на GitHub Pages — браузерная демонстрация на том же наборе данных. Отчёт и DAX-модель доступны в файле Power BI.

| Материал | Что можно посмотреть |
| --- | --- |
| [Определения метрик][metrics] | Числители, знаменатели и поведение фильтров |
| [Модель BI-данных][bi-model] | Таблицы, связи и временной контекст |
| [Меры DAX][dax] | Исходные формулы расчётов |
| [Выводы и гипотезы][findings] | Наблюдения, ограничения и следующие исследования |
| [Исходники PBIP][pbip] · [CSV-данные][data] | Материалы для изучения и воспроизведения отчёта |

**Инструменты:** Power BI Desktop, Power Query, DAX, CSV; HTML, CSS и JavaScript для браузерной демонстрации.

### АИС «Аура» · Дипломный проект

Информационная система персонализированного подбора косметических продуктов с учётом профиля пользователя, состава средств и базы знаний; консультационный чат использует RAG и векторный поиск.

**Мой вклад:** исследование предметной области, формирование требований, описание AS-IS / TO-BE и пользовательских сценариев, проектирование моделей данных и формализация логики рекомендаций.

**[Код и описание проекта →][aura-repo]** · [Презентация проекта][aura-slides] · [Видеопрезентация][aura-video] · [Полный текст ВКР][aura-thesis]

| Аналитический материал | Содержание |
| --- | --- |
| [Спецификация требований][requirements] | Назначение, границы, функции и ограничения системы |
| [Процессы и сценарии][processes] | Участники, AS-IS / TO-BE, сценарии пользователя и служебные процессы |
| [Модель данных][aura-model] | Концептуальная, логическая и физическая модели; PostgreSQL и Weaviate |
| [Бизнес-правила][business-rules] | Условия подбора, ограничения и расчёт совместимости |

<details>
<summary>Посмотреть схемы проекта: процесс TO-BE и концептуальную модель</summary>

**Персонализированный подбор с использованием системы — IDEF0 TO-BE.**

[![Контекстная диаграмма IDEF0 TO-BE системы «Аура»][process-preview]][process-preview]

[Описание процесса и его декомпозиция][processes]

**Концептуальная модель предметной области.**

[![Концептуальная модель данных системы «Аура»][model-preview]][model-preview]

[Сущности, связи и физическая реализация][aura-model]

</details>

**Технический контекст:** PostgreSQL, REST API, Weaviate, RAG; серверная часть, мобильное приложение и веб-интерфейс администрирования.

### Учебные проекты Power BI · Продажи и подготовка данных

[Открыть репозиторий с кейсами, PDF и PBIX →](https://github.com/KristinaShishigina00/power-bi-portfolio)

| Проект | Мой вклад | Материалы |
| --- | --- | --- |
| Northwind | Загрузка через OData, подготовка 2 155 товарных позиций, связи Categories → Products → Orders, показатели продаж и заказов; продолжение со столбцом Sales и справочником из 480 дат | [Кейс](https://github.com/KristinaShishigina00/power-bi-portfolio/tree/main/01-northwind) |
| Financials | Профилирование 700 строк из Excel, проверка типов и агрегаций, сравнение продаж и прибыли по продуктам, странам и месяцам | [Кейс](https://github.com/KristinaShishigina00/power-bi-portfolio/tree/main/02-financials) |
| E-commerce · учебный прототип | Подготовка веб-таблицы с учётом локали, сравнение компаний по продажам, заказам и среднему чеку; описаны ограничения и необходимая сверка итоговых KPI | [Кейс](https://github.com/KristinaShishigina00/power-bi-portfolio/tree/main/03-ecommerce) |

**Инструменты:** Power BI Desktop, Power Query, DAX, Excel, OData.

## Опыт

**Яндекс Музыка · Стажёр-разработчик**  
Сентябрь 2025 — январь 2026

- Спроектировала и реализовала экран уведомления о нехватке памяти с учётом пользовательских сценариев и ограничений ОС.
- Добавила аналитические события для отслеживания показов и действий пользователей, сформулировала требования к мониторингу.
- Анализировала сценарии авторизации и участвовала в унификации логики управления профилем в общем модуле приложения и SDK.

## Образование

**Московский политехнический университет**

- Бакалавриат: прикладная информатика, корпоративные информационные системы — 2026.
- Магистратура: прикладная математика и информатика, системная аналитика больших данных — ожидаемый год окончания 2028.
- Профессиональная переподготовка: нейросетевые технологии — 2024.

**Языки:** русский — родной; английский — B2.

## Связаться со мной

Открыта к задачам автоматизации отчётности, анализа данных и бизнес-анализа.

[Написать в Telegram][telegram] · [krishigina@yandex.ru][email]

[telegram]: https://t.me/krishigina
[portfolio]: https://disk.yandex.ru/i/4tk_phBfyIXgOQ
[email]: mailto:krishigina@yandex.ru
[dashboard]: https://kristinashishigina00.github.io/aura-powerbi/
[powerbi-repo]: https://github.com/KristinaShishigina00/aura-powerbi
[powerbi-preview]: https://raw.githubusercontent.com/KristinaShishigina00/aura-powerbi/main/assets/01-overview.png
[pbix]: https://github.com/KristinaShishigina00/aura-powerbi/blob/main/powerbi/Aura_Business_Analytics.pbix?raw=true
[pbip]: https://github.com/KristinaShishigina00/aura-powerbi/blob/main/powerbi/Aura_PBIP_Source.zip?raw=true
[report-pdf]: https://kristinashishigina00.github.io/aura-powerbi/report.pdf
[metrics]: https://github.com/KristinaShishigina00/aura-powerbi/blob/main/docs/metrics.md
[bi-model]: https://github.com/KristinaShishigina00/aura-powerbi/blob/main/docs/data-model.md
[dax]: https://github.com/KristinaShishigina00/aura-powerbi/blob/main/docs/dax-measures.md
[findings]: https://github.com/KristinaShishigina00/aura-powerbi/blob/main/docs/analytics-report.md
[data]: https://github.com/KristinaShishigina00/aura-powerbi/tree/main/data
[aura-repo]: https://github.com/KristinaShishigina00/Aura
[requirements]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/requirements.pdf
[processes]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/analysis/processes.md
[aura-model]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/analysis/data-model.md
[business-rules]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/analysis/business-rules.md
[aura-thesis]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/thesis.pdf
[aura-slides]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/presentation.pdf
[aura-video]: https://youtu.be/Ott65TCBb2E
[process-preview]: https://raw.githubusercontent.com/KristinaShishigina00/Aura/master/docs/analysis/images/to-be-context.png
[model-preview]: https://raw.githubusercontent.com/KristinaShishigina00/Aura/master/docs/analysis/images/conceptual-model.png
