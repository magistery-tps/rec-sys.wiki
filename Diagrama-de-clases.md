
# Aplicación

## Modelos de persistencia

Las clases persistentes se utilizan como un memento o estado interno de las clases que tiene el comportamiento perse de los recomendadores.

<img src="https://raw.githubusercontent.com/magistery-tps/rec-sys/main/diagrams/persistence-models.svg">

## Comportamiento


Completar

## Jobs

Para calcular las matrices de similitud user-user, item-item se utilizan distintas configuraciones de jobs que corren en una instancia de Airflow. Estos jobs calculas las matrices usando SVD o NFM (Filtros colaborativos) y distintos modelos Bert pre-entrenados. A continuación el diagrama de clases.

<img src="https://raw.githubusercontent.com/magistery-tps/rec-sys/main/diagrams/client-side-behaviour-models.svg">

