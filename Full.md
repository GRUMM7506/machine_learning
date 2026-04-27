🧠 1. Импорты — “инструменты перед работой”
import pandas as pd
import numpy as np
👉 pandas

Главный инструмент для работы с таблицами (как Excel, но умнее).

pd.read_csv() → загрузка данных
df.head() → посмотреть первые строки
df["column"] → взять колонку

👉 Ты будешь жить в pandas.

👉 numpy

Работа с числами и массивами (быстро и эффективно)

👉 В этом проекте используется мало, но:

нужен “под капотом” для sklearn
from sklearn.model_selection import train_test_split
👉 train_test_split

Разделяет данные на:

обучение (train)
проверку (validation)

👉 Зачем?
Чтобы проверить модель на новых данных (иначе ты просто “зазубрил ответы”).

from sklearn.metrics import mean_absolute_error
👉 mean_absolute_error (MAE)

Метрика ошибки:

👉 Простыми словами:

“на сколько в среднем моя модель ошибается”

Если:

MAE = 0.3 → модель ошибается примерно на 0.3 балла счастья
from sklearn.ensemble import RandomForestRegressor
👉 RandomForest

Это много деревьев решений, которые голосуют вместе.

👉 Почему круто:

ловит сложные зависимости
не требует идеальной подготовки данных
from sklearn.linear_model import LinearRegression
👉 Linear Regression

Самая простая модель:

👉 Она думает так:

счастье = a * GDP + b * здоровье + c * свобода

👉 Прямая линия.

from sklearn.tree import DecisionTreeRegressor
👉 Decision Tree

Модель в виде дерева:

если GDP > X:
    счастье = ...
иначе:
    счастье = ...

👉 Простая, но может переобучаться.

from sklearn.impute import SimpleImputer
👉 Imputer

Заполняет пропуски.

👉 Если в данных есть пустые значения:

заменяет на среднее (mean)
from sklearn.compose import ColumnTransformer
👉 ColumnTransformer

Позволяет применять разные обработки к разным колонкам.

👉 Сейчас:

ко всем числам → применяем заполнение пропусков
from sklearn.pipeline import Pipeline
👉 Pipeline (очень важно)

Связывает шаги в цепочку:

данные → очистка → модель → результат

👉 Чтобы не писать всё вручную.

import matplotlib.pyplot as plt
import seaborn as sns
👉 Визуализация
matplotlib — базовые графики
seaborn — красивые графики
📦 2. Загрузка данных
df = pd.read_csv('2015.csv')

👉 Ты загружаешь таблицу в переменную df (dataframe)

df.head()

👉 Показывает первые 5 строк

🔍 3. Анализ
print(df.shape)

👉 Сколько строк и колонок

df.info()

👉 Типы данных:

числа?
строки?
есть ли пропуски?
df.describe()

👉 Статистика:

среднее
минимум
максимум
🧹 4. Очистка данных
df = df.drop(['Country', 'Region', 'Happiness Rank'], axis=1)

👉 Удаляем ненужное

Почему?

Country — строка (не подходит для модели)
Rank — дублирует score
y = df['Happiness Score']

👉 y — это то, что мы хотим предсказать

X = df.drop(['Happiness Score'], axis=1)

👉 X — это входные данные (факторы)

✂️ 5. Делим данные
X_train, X_valid, y_train, y_valid = train_test_split(...)

👉 Разделение:

часть	зачем
train	учим модель
valid	проверяем
⚙️ 6. Подготовка данных
numeric_cols = X.select_dtypes(include=['int64', 'float64']).columns

👉 Берём только числовые колонки

numeric_transformer = SimpleImputer(strategy='mean')

👉 Заполняем пропуски средним значением

preprocessor = ColumnTransformer(...)

👉 Говорим:

“ко всем числам применить обработку”

🧪 7. Функция оценки
def evaluate_model(model):

👉 Функция = чтобы не писать одно и то же 10 раз

pipeline = Pipeline(...)

👉 Шаги:

очистка
обучение модели
pipeline.fit(X_train, y_train)

👉 Обучаем модель

preds = pipeline.predict(X_valid)

👉 Модель делает предсказания

return mean_absolute_error(...)

👉 Считаем ошибку

🆚 8. Сравнение моделей
models = {...}

👉 Список моделей

for name, model in models.items():

👉 Прогоняем каждую модель

results[name] = mae

👉 Сохраняем результат

💥 9. Feature Importance (самое важное)
importances = model.feature_importances_

👉 Показывает:

какие факторы влияют сильнее всего

importance_df = pd.DataFrame(...)

👉 Создаём таблицу:

| feature | importance |

👉 Это твой главный козырь на защите.

📊 10. График важности
sns.barplot(...)

👉 Столбчатый график:

сверху → самые важные факторы
📊 11. Корреляция
sns.heatmap(df.corr(), ...)

👉 Показывает:

какие признаки связаны между собой
🧠 Вся логика проекта в 1 предложении

👉 Мы берём данные → чистим → обучаем модели → сравниваем → смотрим, что влияет на счастье

⚡ Как объяснить это преподу за 20 секунд

Я использовал датасет World Happiness.
Построил модели (линейную, дерево, случайный лес), чтобы предсказать уровень счастья.
Сравнил их по MAE — лучшей оказалась RandomForest.
Также проанализировал важность признаков и выяснил, что ключевыми факторами являются GDP, здоровье и социальная поддержка.