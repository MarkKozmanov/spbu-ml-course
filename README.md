# СПбГУ · Курс прикладного машинного обучения

Условия домашних заданий и ссылки на решения собраны в этом README.

## ДЗ #1

Найти и согласовать со мной датасет.

Обучить как минимум 2 разных архитектуры сетей, использовать разобранные на занятии техники:

- Итеративная аугментация
- Итеративная разморозка слоев с адаптивным lr
- Псевдолейблинг

[Решение в Jupyter Notebook](https://github.com/MarkKozmanov/spbu-ml-course/blob/hw_syke_pseudolabelling/hw_syke_pseudolabelling/syke-plankton-class.ipynb) ·
[Инструкция по запуску и результаты](https://github.com/MarkKozmanov/spbu-ml-course/blob/hw_syke_pseudolabelling/hw_syke_pseudolabelling/RUN.md)

## ДЗ #2

Сгенерировать или найти датасет асессорских оценок, посчитать по нему разные статистики и описать почему они похожи на реальные данные.

Применить методы агрегации:

- Majority Vote
- Weighted Majority Vote
- Dawid Skene

Замерить качество, сделать выводы.

[Ноутбук с решением и результатами](https://github.com/MarkKozmanov/spbu-ml-course/blob/hw2_assessor_aggregation/hw2_assessor_aggregation/assessor_aggregation.ipynb) ·
[Инструкция по запуску](https://github.com/MarkKozmanov/spbu-ml-course/blob/hw2_assessor_aggregation/hw2_assessor_aggregation/RUN.md)

## ДЗ №3. Квантизация векторов

Взять три датасета.

- Случайные векторы.
- Эмбеддинги слов или текстов, которые по построению должны хорошо кластеризоваться.
- Случайно выбранные центры кластеров со случайным шумом. Такой искусственный датасет тоже должен хорошо кластеризоваться по построению.

Для каждого датасета выполнить квантизацию тремя методами (Product, Additive и Tree Quantization), посчитать ошибку представления и сделать выводы.

[Ноутбук с решением, таблицами, графиком и выводами](https://github.com/MarkKozmanov/spbu-ml-course/blob/hw3_vector_quantization/hw3_vector_quantization/hw3_vector_quantization.ipynb)

## ДЗ №4. Разметка датасета с помощью LLM

Выбрать любую задачу разметки датасета, решаемую при помощи LLM. Для повышения качества и экономии токенов проверить запрос на английском, обвязки вроде Ponytail, использование лимитов в часы низкой нагрузки, выбор модели по соотношению цены и качества и GEPA (автотюнинг промптов). Можно предложить другие способы экономии и улучшения качества.

Сравнить решения на небольшом бенчмарке с ручной разметкой. Измерить время, качество и расход токенов для каждого изменения и сделать выводы о том, что влияет сильнее всего.

[Ноутбук с результатами](hw4_llm_labeling/hw4_llm_labeling.ipynb) · [Бенчмарк](hw4_llm_labeling/hw4_benchmark_split.csv) · [Инструкция по запуску](hw4_llm_labeling/README.md)
