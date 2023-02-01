## Steps

**Step 1**: Activar environment.

```bash
$ conda activate rec-sys
```

**Step 2**: Calcular matrices de distancia user-to-user e item-to-item utilizando las interacciones de los usuarios a través del modelo SVD.

```bash
$ cd recsys
$  python bin/svd_distance_matrix_job.py
```

**Step 3**: Calcular matrices de distancia user-to-user e item-to-item utilizando las interacciones de los usuarios a través del modelo NMF.

```bash
$ cd recsys
$  python bin/nmf_distance_matrix_job.py
```

Ambos jobs calcular matrices de distancia user-user/item-item en base a la matriz de rating predicha por cada model (SVD/NMF). Luego, realizan un upsert de estas matrices en la base de datos, insertando unicamente los N vecinos mas cercanos en ambos casos (user-user/item-item). Cada matrix esta versionada. Es decir, que cada ejecución de un job crear una nueva versión de la matrix. Finalmente, ambas matrices queda asociadas a una entidad en la base de datos que representa al modelo con el que fue predicha.


**Step 4**: Calcular la matriz de distancia item-to-item utilizando el titulo y la description de los items con distintos modelosBERT  pre entrenados.

```bash
$ cd recsys
$  python bin/all_minilm_l6_v2_bert_item_distance_matrix_job.py
```

```bash
$ cd recsys
$  python bin/all_minilm_l12_v2_bert_item_distance_matrix_job.py
```

```bash
$ cd recsys
$  python bin/all_mpnet_base_v2_bert_item_distance_matrix_job.py
```

```bash
$ cd recsys
$  python bin/multi_qa_mpnet_base_dot_v1_bert_item_distance_matrix_job.py
```



