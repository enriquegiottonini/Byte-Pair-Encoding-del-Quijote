# Byte Pair Encoding del Quijote

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

Proyecto para la clase de Procesamiento de Lenguaje Natural sobre el algoritmo de *Byte Pair Encoding*
(BPE) para generar un vocabulario de tipos a partir de un texto (corpus = *El Quijote*). Después, un
encoder usa ese vocabulario para tokenizar otros tres libros y medir qué tanto del texto queda fuera del
vocabulario.

> **In English:** Byte Pair Encoding implemented from scratch in Python and trained on *Don Quixote* to
> build subword vocabularies of 1,000 to 8,000 merges. An encoder then tokenizes three other Spanish books,
> and the project measures the share of out-of-vocabulary tokens.

**Equipo:** Enrique Giottonini, Andrés Burruel, Jorge Rascón y Abraham Villalba.

## Cómo correrlo

Solo usa la biblioteca estándar de Python. Abre la libreta y córrela en orden:

```bash
jupyter notebook byte_pair_encoding.ipynb
```

Codificar los libros completos tarda entre 26 y 96 minutos por libro, así que la libreta usa las primeras
1,000 líneas de cada uno (`corpus/extract_*.txt`).

## Resultados

Error = tokens fuera del vocabulario / tokens totales, con el vocabulario de 8,000 uniones sin los tipos de frecuencia menor a 300 (menos es mejor):

| Corpus | Sin pretokenización | Con pretokenización |
|---|---|---|
| *La Gitanilla* (Cervantes, 1613) | 0.2631 | 0.3189 |
| *Fuenteovejuna* (Lope de Vega, 1619) | 0.3053 | 0.3918 |
| *El caballero encantado* (Pérez Galdós, 1909) | 0.2594 | 0.3108 |

La versión con pretokenización sale peor porque solo cambió el vocabulario, no el preprocesamiento del
texto que se codifica. Las conclusiones completas están al final de la libreta.

## Estructura

```
byte_pair_encoding.ipynb  <- el algoritmo, el encoder y las métricas
corpus/                   <- El Quijote y los tres libros de prueba
outputs/                  <- vocabularios de 1,000 a 8,000 uniones, con y sin pretokenización
encodings/                <- los libros de prueba ya codificados
```

**Fuentes**

* [Byte Pair Encoding (Lei Mao) ](https://leimao.github.io/blog/Byte-Pair-Encoding/)
* [Byte-Pair Encoding: Subword-based tokenization algorithm (Chetna Khanna) ](https://towardsdatascience.com/byte-pair-encoding-subword-based-tokenization-algorithm-77828a70bee0)

## Licencia

El código de este repositorio usa la licencia [GPL-3.0](LICENSE).
