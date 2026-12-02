# Particiones fijas

Fijadas **antes** de entrenar. No se cambian: todos los experimentos del paper usan estas mismas.

## Sintético: `data/synthetic/v1.1.2_300k/`

| Archivo | Pares | Oraciones fuente distintas |
|---|---|---|
| `chulupi_300k_train_ids.txt` | 295.754 | 291.308 |
| `chulupi_300k_dev_ids.txt` | 3.008 | 2.973 |
| `chulupi_300k_test_ids.txt` | 3.025 | 2.973 |

- Un `id` por línea. Son los `id` de los TSV y del JSONL.
- **Agrupadas por oración fuente.** Las variantes de género ("El político es presidente" / "La política es presidenta") comparten la oración Chulupi y van siempre a la misma partición. Ninguna oración fuente aparece en dos particiones, ni en modo B ni en modo A (comprobado).
- **Mismos `id` para los dos modos.** Así B y A se entrenan y se evalúan sobre las mismas ideas.
- Se generaron con el código de la sección 6 de [`DATASET_AGENTES.md`](../../DATASET_AGENTES.md): reparto 98/1/1 % de los grupos y semilla `20261201`.

## Real: AmericasNLP 2021, aymara–español

Se usan las particiones oficiales tal cual. El notebook `notebooks/entrenamiento_chulupi.ipynb` las descarga de [AmericasNLP/americasnlp2021](https://github.com/AmericasNLP/americasnlp2021):

| Partición | Archivos | Pares |
|---|---|---|
| train | `data/aymara-spanish/train.{aym,es}` | 6.531 |
| dev | `data/aymara-spanish/dev.{aym,es}` | 996 |
| test | `test_data/test.{aym,es}` | 1.003 |

El **test real** es el que decide los resultados del paper. No se usa para elegir modelos ni hiperparámetros; para eso está el dev.
