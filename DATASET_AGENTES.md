# Guía para agentes: cómo usar el dataset sintético Chulupi Lang

Lee esto antes de entrenar, evaluar o regenerar con los datos de este repositorio. Las rutas son relativas a la raíz del repositorio (rama `dev/Camilo`).

## 1. Qué es y para qué sirve

- **Objetivo del proyecto:** un traductor **aymara boliviano → español**. Hay pocos datos reales, así que el modelo se **preentrena** con un idioma inventado, Chulupi Lang, que copia la gramática del aymara (orden SOV, sufijos, caída de vocales). Después se ajusta con datos reales de aymara.
- **El dataset:** pares *oración Chulupi → oración española*, generados por reglas y verificados automáticamente. No son traducciones de textos reales.
- **Especificación:** `docs/specification/chulupi_lang_spec.md` (v1.1.2). Cada regla tiene un código `CH-xxx`.

## 2. Qué dataset usar

| Carpeta | Pares | Uso |
|---|---|---|
| `data/synthetic/v1.1.2_300k/` | 301.787 | **Usa este.** Es la versión vigente, con la capa de realismo R23. |
| `data/synthetic/v1.1.2_100k/` | 100.523 | Versión anterior, sin realismo: cerca del 35 % de oraciones absurdas. Solo sirve para comparar. |
| `data/synthetic/v1.1_1k/` | 1.000 | Prototipo con **otro léxico** (otras raíces). No lo mezcles con los demás. |

Reglas:
- **No concatenes** el 300k con el 100k. Comparten raíces y gramática, así que se repiten oraciones (habría fuga entre particiones), y el 100k tiene la calidad más baja.
- **No mezcles** el 1k con nada. La misma palabra española tiene allí otra raíz, y 46 raíces significan otra cosa.

## 3. Archivos de `data/synthetic/v1.1.2_300k/`

| Archivo | Contenido |
|---|---|
| `chulupi_modo_B.tsv` | Pares modo B → español. Columnas: `src`, `tgt`, `id`. 301.787 filas más la cabecera. |
| `chulupi_modo_A.tsv` | Pares modo A → español. Mismas columnas, los mismos `id` y el mismo `tgt` que el modo B. |
| `chulupi_dataset_300k.jsonl.gz` | Formato completo: un JSON por línea (sección 5). |
| `informe.md` | Resultado de las verificaciones V01–V31, distribuciones, cobertura y tiempos. |
| `README.md` | Cómo se generó y qué cambia frente al 100k. |

### Modo B y modo A

Los dos modos expresan la **misma idea** con la misma gramática, las mismas raíces inventadas y el mismo español. Solo cambian los sufijos y las palabras gramaticales:
- **Modo B:** sufijos y palabras gramaticales **reales** del aymara (`-xa`, `-wa`, `naya`, `jani`).
- **Modo A:** los mismos elementos **inventados**, con una equivalencia fija desde B (`-xa` → `-xu`, `-wa` → `-yi`, `naya` → `muqi`).

El modo A es el **grupo de control** del paper. Para saber de dónde viene la mejora, entrena dos modelos con la misma configuración (uno con B y otro con A) y compáralos sobre el aymara real:
- Si B supera a A, la mejora viene de haber visto los sufijos reales.
- Si rinden igual, lo que ayuda es la estructura aglutinante en sí.

Ejemplo (fila `P00000001`):

| | Oración |
|---|---|
| Modo B | `Jupanakaxa pustimchi musana jachkapxiwa.` |
| Modo A | `Kaxisuluxu pustimchi musana jachkamtuyi.` |
| Español | `Ellos utilizaron el guante antes.` |

## 4. Cómo cargarlo

Los TSV no tienen comillas ni tabuladores dentro del texto. Léelos **sin interpretar comillas**, porque las palabras llevan apóstrofo (`t'ant'a`).

```python
import csv
import pandas as pd

B = pd.read_csv("data/synthetic/v1.1.2_300k/chulupi_modo_B.tsv", sep="\t", quoting=csv.QUOTE_NONE,
                dtype=str, keep_default_na=False, encoding="utf-8")
A = pd.read_csv("data/synthetic/v1.1.2_300k/chulupi_modo_A.tsv", sep="\t", quoting=csv.QUOTE_NONE,
                dtype=str, keep_default_na=False, encoding="utf-8")
assert len(B) == len(A) == 301_787 and (B["id"] == A["id"]).all() and (B["tgt"] == A["tgt"]).all()

# Formato completo
J = pd.read_json("data/synthetic/v1.1.2_300k/chulupi_dataset_300k.jsonl.gz", lines=True, compression="gzip")
```

Con Hugging Face `datasets`:

```python
from datasets import load_dataset
ds = load_dataset("csv", data_files="data/synthetic/v1.1.2_300k/chulupi_modo_B.tsv", delimiter="\t",
                  quoting=3, keep_default_na=False)          # quoting=3 = csv.QUOTE_NONE
```

## 5. Esquema del JSONL (CH-1301)

```json
{"id": "P00000001", "version_spec": "1.1.2", "version_lexico": "1.0",
 "idea": {"id": "I0000001", "predicado": "verbo", "modalidad": "afirmativa", "tiempo": "SIMP",
          "verbo": "L12197", "sujeto": {"persona": 3, "expreso": "pronombre", "plural": true, "genero": "m"},
          "od": {"n": "L11568"}, "adv_t": "L12765", "posicion_wa": "verbo"},
 "b": "Jupanakaxa pustimchi musana jachkapxiwa.",
 "a": "Kaxisuluxu pustimchi musana jachkamtuyi.",
 "es": "Ellos utilizaron el guante antes.",
 "palabras_b": [["jupa", ["PL", "TOP"]], ["pustimchi", []], ["musana", []], ["jachka", ["PL.V", "P3", "AFF"]]],
 "dv": []}
```

| Campo | Qué es |
|---|---|
| `idea` | La representación de la que salen las tres oraciones (esquema en la especificación, CH-1101). Los ids `L…` están en `data/lexicon/lexico_con_raices_v1.0.csv`. |
| `b`, `a`, `es` | Las tres oraciones; son las mismas de los TSV. |
| `palabras_b` | Cada palabra del modo B como `[base, [ids de sufijos]]`. Sirve para estudiar la segmentación morfológica o para tokenizadores conscientes de morfemas. |
| `dv` | Reglas [DERIVADA] que usa el par: formas deducidas de la gramática, sin un ejemplo atestiguado en ella (Anexo A de la especificación). Una lista vacía significa que todas las formas siguen un patrón atestiguado. |

Campos útiles para estratificar o analizar: `idea.predicado` (verbo, ser, estar, tener), `idea.modalidad` (afirmativa, negativa, pregunta_si_no, pregunta_info), `idea.tiempo` (SIMP, FUT, REM.C, REM.L) e `idea.sujeto.persona` (1–4).

## 6. Particiones train/dev/test (ya fijadas)

**Usa las de `data/splits/`** (ver su `README.md`): `chulupi_300k_{train,dev,test}_ids.txt`, con 295.754, 3.008 y 3.025 pares. No las regeneres.

```python
ids = {p: set(open(f"data/splits/chulupi_300k_{p}_ids.txt", encoding="utf-8").read().split()) for p in ("train", "dev", "test")}
B_train = B[B["id"].isin(ids["train"])]                 # igual con A, dev y test
```

Cómo se hicieron:

1. **Agrupadas por la oración fuente (`src`).** Hay 4.175 oraciones de modo B que aparecen dos o más veces (8.708 filas). Son siempre variantes de género cuyo español solo cambia en el género: `P'urixa suqllawa.` → "El político es presidente." / "La política es presidenta.". Todas las filas con el mismo `src` van a la misma partición.
2. **Mismos `id` en los dos modos.** Así el modelo B y el modelo A se evalúan sobre las mismas ideas.
3. **Semilla fija** (`20261201`), con este código:

```python
import numpy as np
grupos = B["src"].astype("category").cat.codes          # un grupo por oración fuente
rng = np.random.default_rng(20261201)
u = rng.permutation(grupos.unique())
corte_dev, corte_test = int(.98 * len(u)), int(.99 * len(u))
particion = dict(zip(u, ["train"] * corte_dev + ["dev"] * (corte_test - corte_dev) + ["test"] * (len(u) - corte_test)))
B["split"] = grupos.map(particion)
A["split"] = B["split"].values                          # mismos id y mismo orden (comprobado arriba)
```

El test **definitivo** del proyecto es aymara **real** (AmericasNLP 2021, `test_data/test.aym`), no este dataset. Un dev/test sintético solo sirve para vigilar el preentrenamiento.

### Entrenamiento

`notebooks/entrenamiento_chulupi.ipynb` hace el experimento completo en Colab con NLLB-200 y LoRA, en cuatro condiciones:
- `cero`: NLLB sin ajuste;
- `base`: solo aymara real;
- `B`: Chulupi B y después aymara real;
- `A`: Chulupi A y después aymara real.

El notebook usa estas particiones, descarga AmericasNLP, guarda todo en Google Drive (si Colab se desconecta, continúa donde se quedó) y termina con una tabla de chrF++ y BLEU, con prueba de significancia.

## 7. Detalles de texto y tokenización

- **Unicode NFC.** El apóstrofo interno es siempre U+0027 (`'`), parte de letras como `t'`, `ch'` o `q'`. No lo separes como puntuación.
- **Vocales largas** precompuestas: `ä ï ü` (son sufijos de tiempo y persona); también aparece la `ñ`. Comprueba que el tokenizador no las descomponga.
- Mayúscula inicial y puntuación final (`.` o `¿…?`) en las tres lenguas.
- Oraciones cortas: en promedio 3,6 palabras en Chulupi y 5,8 en español; como máximo 114 caracteres. Una palabra Chulupi puede llevar hasta 6 sufijos (`sasllamchhanakajanktawa`).
- Si el modelo base es multilingüe (por ejemplo NLLB-200), conviene un código de lengua propio para Chulupi B y otro para A, o reutilizar el de aymara (`ayr_Latn`) solo para el modo B. Decídelo junto con el diseño del experimento.

## 8. Calidad y límites conocidos

- **Verificación automática:**
  - 0 errores en V01–V31;
  - una sola traducción por oración (V26), salvo las variantes de género;
  - 49,5 % de los pares con alguna regla [DERIVADA], dentro del tope del 50 %.
- **Realismo:** en muestras revisadas a mano, cerca del **11 %** de las oraciones siguen siendo raras ("Ellas encuentran diez países."). La revisión fue del equipo, no de un hablante nativo.
- **Distribución:**
  - "ser", "estar" y "tener" están algo por debajo de los pesos de la especificación (sus frases cortas se repiten y se descartan);
  - 15 nombres de tiempo (lunes, marzo…) aparecen menos de 20 veces.
- **Léxico:** 2.213 entradas en uso. Las raíces son inventadas y se filtraron contra 43.437 palabras reales del aymara (`data/lexicon/palabras_reales.txt`).
- **Distribución del español:** el pasado simple sin adverbio se traduce siempre en presente (CH-1001), así que el español sintético tiene más presente que el real.

## 9. Regenerar o generar más

- **Generador:** `notebooks/chulupi_generador.ipynb`. Funciona en Colab (descarga la rama `dev/Camilo`) o en local con Python 3.11+, `pyyaml` y `pandas`.
- **Parámetros** (celda 0.2):
  - `N_PARES` (360.000 da unos 300.000 tras quitar duplicados);
  - `SEMILLA`;
  - `PROB_RECHAZO_DV` y `MAX_PROP_POR_DV` (tope de reglas [DERIVADA]).
- **Tiempo:** unos 37 minutos para 360.000 ideas en una computadora con 12 GB de RAM.
- **Salida:** `salida/pares/` (carpeta ignorada por git). Para publicar, copia la salida a una carpeta **nueva** de `data/synthetic/`. No sobrescribas una versión publicada.
- **Qué se puede tocar:**
  - El vocabulario y las combinaciones permitidas se ajustan en `data/lexicon/realismo.yaml` (regla R23) y en `src/chulupi/revision_lexico.py`.
  - **No cambies las raíces** de `data/lexicon/lexico_con_raices_v1.0.csv` (CH-309). Si hace falta, sube `VERSION_LEXICO` y regenera todo.
- **Pruebas:** antes de generar corren 128 pruebas. Si alguna falla, el notebook se detiene y no escribe nada.

## 10. Mapa rápido

| Ruta | Qué es |
|---|---|
| `data/synthetic/v1.1.2_300k/` | El dataset vigente |
| `notebooks/chulupi_generador.ipynb` | El generador |
| `notebooks/entrenamiento_chulupi.ipynb` | El experimento: NLLB-200 + LoRA, condiciones cero / base / B / A |
| `data/splits/` | Particiones fijas del sintético (y cuáles se usan del real) |
| `docs/specification/chulupi_lang_spec.md` | La especificación (v1.1.2) |
| `data/lexicon/realismo.yaml` | Capa de realismo R23 |
| `data/lexicon/lexico_con_raices_v1.0.csv` | Léxico con las raíces (no editar raíces) |
| `data/lexicon/conjugaciones.csv` | Conjugaciones del español (revisadas) |
| `docs/decisiones/PREGUNTAS.md` | Decisiones tomadas y preguntas abiertas |
| `docs/avances/300k.html` | Resumen visual para el equipo |
