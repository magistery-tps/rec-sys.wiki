## Steps

**Step 1**: Activar environment.

```bash
$ conda activate rec-sys
$ cd recsys
```

**Step 2**: Calcular matrices de distancia user-to-user e item-to-item utilizando las interacciones de los usuarios a través del modelo SVD.

```bash
$  python bin/svd_distance_matrix_job.py
```

**Step 3**: Calcular matrices de distancia user-to-user e item-to-item utilizando las interacciones de los usuarios a través del modelo NMF.

```bash
$  python bin/nmf_distance_matrix_job.py
```

Ambos jobs calcular matrices de distancia user-user/item-item en base a la matriz de rating predicha por cada model (SVD/NMF). Luego, realizan un upsert de estas matrices en la base de datos, insertando unicamente los N vecinos mas cercanos en ambos casos (user-user/item-item). Cada matrix esta versionada. Es decir, que cada ejecución de un job crear una nueva versión de la matrix. Finalmente, ambas matrices queda asociadas a una entidad en la base de datos que representa al modelo con el que fue predicha.


**Step 4**: Calcular matrices de distancia item-to-item utilizando el título y la descripción de los items con distintos modelos BERT pre entrenados.

```bash
$  python bin/all_minilm_l6_v2_bert_item_distance_matrix_job.py
```

```bash
$  python bin/all_minilm_l12_v2_bert_item_distance_matrix_job.py
```

```bash
$  python bin/all_mpnet_base_v2_bert_item_distance_matrix_job.py
```

```bash
$  python bin/multi_qa_mpnet_base_dot_v1_bert_item_distance_matrix_job.py
```
