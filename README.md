# Pothole-aware routing: Dijkstra vs. A\* vs. Bellman-Ford

![Python](https://img.shields.io/badge/Python_3.14-3776AB?style=flat&logo=python&logoColor=white)
![OSMnx](https://img.shields.io/badge/OSMnx-OpenStreetMap-7EBC6F?style=flat&logo=openstreetmap&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-graphs-2C5BB4?style=flat)
![SciPy](https://img.shields.io/badge/SciPy-statistics-8CAAE6?style=flat&logo=scipy&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Undergraduate thesis (Faculty of Engineering, Universidad Nacional de Itapúa, Paraguay) by **Pedro Kazlauskas Kondratiuk** and **Mohamed Ghaleb El Zein**.

**How much does a route have to detour to avoid potholes — and which shortest-path algorithm finds it fastest?** We build the real street network of Encarnación (Paraguay) and Jersey City (USA) from OpenStreetMap, attach georeferenced pothole records to each street segment, penalize segments by pothole severity and compare Dijkstra, A\* and Bellman-Ford on the same origin-destination pairs.

<p align="center">
  <img src="docs/img/search-expansion.gif" alt="Search expansion of Dijkstra, A* and Bellman-Ford on the street network of Encarnación">
  <br><sub>The three algorithms searching the same trip in Encarnación. All of them find the same optimal route; A* gets there after expanding 74 intersections instead of Dijkstra's 172.</sub>
</p>

## Key results (Encarnación, 200 origin-destination pairs)

| Pothole penalty α | Potholes on the route (avg.) | Extra distance | Nodes expanded — Dijkstra | Nodes expanded — A\* |
| :---: | :---: | :---: | :---: | :---: |
| 0 (shortest path) | 30.2 | — | 103.5 | 23.5 |
| 1 | 20.3 (**−33 %**) | +0.2 % | 108 | 31.5 |
| 5 | 17.3 (**−43 %**) | +4.4 % | 101.5 | 52 |

<sub>Node counts are medians per query; potholes and distance are means over the 200 pairs.</sub>

- **Avoiding potholes is cheap.** With a moderate penalty (α = 1) routes go through a third fewer potholes while being only 0.2 % longer.
- **A\* is the fastest in every scenario.** Its median speed-up over Dijkstra goes from about 2.8× without penalty to 1.6× at α = 5: the stronger the penalty, the less informative the straight-line heuristic becomes. All differences are statistically significant (Friedman test and Wilcoxon with Holm correction, p < 0.001).
- **Bellman-Ford is the slowest**: it needs about 12 full passes over the 348 street segments for every query.
- **All results are verified.** In 3,000 of 3,000 queries the three algorithms return exactly the same cost, and that cost matches NetworkX's reference implementation.
- The full run was reproduced on a second machine: all 96,000 measurement rows matched in every hardware-independent value.

| Pothole severity per street segment | One trip, three penalty levels |
| :---: | :---: |
| <img src="docs/img/severity.png" width="380" alt="Street segments colored by pothole severity"> | <img src="docs/img/routes.png" width="330" alt="Routes for alpha 0, 1 and 5"> |
| Darker red = more potholes per meter | The heavier the penalty, the more the route detours around damaged streets |

## How it works

1. **Street graph** — the drivable network is downloaded from OpenStreetMap with OSMnx (one-way streets included) and segment lengths are measured in the UTM plane.
2. **Pothole severity** — every pothole record is assigned to the nearest segment (≤ 20 m). Severity is pothole density, `d(e) = potholes(e) / length(e)`, normalized as `s(e) = min(1, d(e) / d95)`.
3. **Cost function** — `w(e) = length(e) · [1 + α · s(e)]`, with α ∈ {0, 0.5, 1, 2, 5}. A\* uses the straight-line UTM distance, which stays admissible because `w(e) ≥ length(e)`.
4. **Benchmark** — 200 random origin-destination pairs per city (≥ 300 m apart), each query timed 5 times with `perf_counter_ns` and the garbage collector off, counting expanded nodes, relaxations and passes.
5. **Statistics** — Friedman test with Kendall's W, pairwise Wilcoxon tests with Holm correction.

## Quick start

```bash
pip install -r requirements.txt
python src/ejecutar.py --area encarnacion     # ~2 min
python src/analisis.py --area encarnacion
python src/mapas.py --area encarnacion
python src/animaciones.py --area encarnacion --alfa 1.0
```

Jersey City (`--area jersey_city`, 6,664 potholes) takes about 3 hours. Code and comments are in Spanish; the full documentation follows below.

---

# Versión en español: Evaluación comparativa de Dijkstra, A\* y Bellman-Ford según la severidad de baches

Código y datos del Trabajo Final de Grado de **Pedro Kazlauskas Kondratiuk** y **Mohamed Ghaleb El Zein**, Facultad de Ingeniería — Universidad Nacional de Itapúa. Tutor: MSc. Nestor Tapia.

Este repositorio contiene la canalización que produce los resultados del Capítulo 5 de la memoria (MTFG) y permite regenerarlos (Anexo D). Implementa el protocolo aprobado en el Proyecto de Trabajo Final de Grado (PTFG rev6, Metodología de la Investigación).

---

## Qué hace

Construye un grafo dirigido de la red vial a partir de OpenStreetMap, le asigna los registros georreferenciados de baches, calcula la severidad de cada tramo, aplica una función de costo que la combina con la distancia y compara Dijkstra, A\* y Bellman-Ford sobre los mismos pares origen-destino.

| Concepto | Definición |
| --- | --- |
| Clase de un registro | Bache individual (aporta 1) o agrupación de baches próximos (aporta *b* = 12) |
| Severidad del tramo | `d(e) = baches(e) / ℓ(e)`, `s(e) = mín(1, d(e) / d95)` |
| Costo del tramo | `w(e) = ℓ(e) · [1 + α · s(e)]`, con α ∈ {0; 0,5; 1; 2; 5} |
| Heurística de A\* | Distancia euclidiana en coordenadas UTM; admisible porque `w(e) ≥ ℓ(e)` |
| Exposición de una ruta | Cantidad de baches de los tramos recorridos |

`ℓ(e)` se mide sobre la geometría del tramo en el plano UTM, no con la longitud esférica de OSMnx (ver más abajo).

### Clases por ciudad

- **Encarnación**: la clase la asignaron los autores del relevamiento mediante el color del ícono del KML (verde = individual, 322; azul = agrupación, 37). No se reagrupa.
- **Jersey City**: los registros son puntos sueltos y la clase se asigna con dos modelos, solo para esta ciudad.
  - **M1, proporción igualada**: se sortean exactamente el 10,3 % de los registros como agrupación (687 de 6.664), en 30 réplicas.
  - **M2, radio de 10 m**: los registros a ≤ 10 m entre sí, encadenados, forman un grupo, que se reduce a su centroide con clase agrupación. Salen 4.607 individuales y 798 agrupaciones.

---

## Instalación

Requiere Python 3.14 (el entorno de medición usó 3.14.5).

```bash
pip install -r requirements.txt
```

Las versiones están fijadas en `requirements.txt`.

## Uso

```bash
python src/ejecutar.py --area encarnacion
python src/ejecutar.py --area jersey_city            # modelos M1 y M2
python src/analisis.py --area encarnacion
python src/analisis.py --area jersey_city
python src/mapas.py --area encarnacion
python src/mapas.py --area jersey_city
python src/sensibilidad.py --area encarnacion        # complementario
python src/sensibilidad.py --area jersey_city
```

`--prueba` corre una muestra reducida (5 pares, 1 réplica) para comprobar que todo funciona. Sus salidas llevan el sufijo `_prueba`.

Tiempos en el equipo de medición: Encarnación tarda alrededor de 1,5 min; Jersey City, alrededor de 3 h, casi todo en las 30 réplicas de M1. La corrida de Jersey City guarda cada réplica al terminar y, si se interrumpe, se retoma salteando las ya hechas.

---

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `datos/crudos/` | Fuentes tal como se descargaron. No se editan nunca |
| `datos/derivados/cache_osm/` | Copia de la red de OpenStreetMap descargada el 03/09/2026. Debe usarse esta copia: una descarga nueva puede diferir |
| `src/` | Módulos de la canalización |
| `resultados/tablas/` | Mediciones, resúmenes, pruebas estadísticas y verificación |
| `resultados/figuras/` | Gráficos, en PNG a 300 ppp y PDF |
| `resultados/mapas/` | Mapas de red, severidad, rutas y sentidos |

| Módulo | Responsabilidad |
| --- | --- |
| `config.py` | Carga `config.yaml`. Ningún otro módulo define constantes |
| `preparacion.py` | Lectura, depuración y asignación de clase (observada, M1, M2) |
| `grafo.py` | Construcción, longitudes en UTM, asignación espacial, severidad y costo |
| `algoritmos.py` | Dijkstra, A\* y Bellman-Ford, instrumentados |
| `metricas.py` | Longitud, costo, exposición e informatividad de una ruta |
| `experimento.py` | Pares, cronometraje, verificación contra NetworkX y registro |
| `ejecutar.py` | Orquesta una corrida completa |
| `verificacion.py` | Integridad, admisibilidad, sentidos y coherencia de trazas |
| `analisis.py` | Resúmenes, Friedman, W de Kendall, Wilcoxon con Holm, aceleración de A\* y figuras |
| `mapas.py` | Mapas por ciudad y modelo |
| `sensibilidad.py` | Sensibilidad a *b* y al radio de M2 |
| `entorno.py` | Registra el equipo y las versiones en cada corrida |
| `trazas.py`, `animaciones.py` | Videos de la búsqueda (material extra, no forman parte de la memoria) |

---

## Protocolo de medición

- 200 pares por ciudad en la mayor componente fuertemente conexa, a ≥ 300 m en línea recta, sorteados con la semilla maestra. Son los mismos para los tres algoritmos, todos los α, ambos modelos y todas las réplicas.
- Cada consulta se repite 5 veces con `time.perf_counter_ns` y el recolector de basura suspendido; se descarta la primera y se guarda la mediana de las cuatro restantes, junto con los cuatro valores.
- Contadores:
  - nodos expandidos (Dijkstra y A\*);
  - relajaciones (toda evaluación de `d(u) + w(u, v)` frente a `d(v)`);
  - mejoras (las relajaciones que redujeron `d(v)`);
  - pasadas (Bellman-Ford).
- Bellman-Ford itera hasta que ninguna distancia cambia (formulación de Bellman, 1958) y luego verifica que no haya ciclos negativos.
- **Verificación en cada consulta**: los tres costos deben coincidir entre sí y con NetworkX (tolerancia relativa 10⁻⁹). `analisis.py` se niega a analizar una tabla con consultas no verificadas.

## Decisiones de implementación

- **Longitudes en el plano UTM.** OSMnx calcula `length` sobre una esfera, mientras que la heurística de A\* es una recta en UTM, que usa el elipsoide. En tramos este-oeste la longitud esférica quedaba por debajo de la recta, con 2 violaciones de admisibilidad en la prueba, de hasta 0,23 m. Por eso `ℓ(e)` se mide sobre la geometría proyectada; difiere de la de OSMnx en un 0,37 % como máximo. La de OSMnx se conserva en `length_osmnx`.
- **Duplicados.** Solo se descartan registros idénticos en todos sus campos. En Jersey City, 493 coordenadas se repiten en 2 o más registros, pero todos difieren en la fecha: son reparaciones distintas y se conservan las 6.664.
- **Sentidos de circulación.** Se toman de OpenStreetMap. Si hiciera falta corregir alguno, se agrega en `datos/crudos/sentidos_corregidos.csv` (`nombre_calle,sentido`, con `unico` o `doble`); hoy no tiene filas.

## Los datos

**Encarnación**: `datos/crudos/Capa Baches.kml`.
- Es el relevamiento ciudadano de J. Schmalko con estudiantes de Ingeniería de la UNI, de marzo de 2025.
- Cubre 2,89 km² del microcentro, delimitados por las avenidas Irrazábal, Caballero, Francia y Costanera República del Paraguay con calle Iturbe.
- Tiene 359 marcas, cada una con identificador, coordenadas, de 1 a 4 fotos y color. No incluye dimensiones ni severidad.
- **Versión publicada:** el archivo de este repositorio no incluye las descripciones de las marcas, que contenían los enlaces a las fotos alojadas por los autores del relevamiento. Conserva el identificador, las coordenadas y el estilo (color) de cada marca, que es todo lo que usa el código; los 359 registros leídos son idénticos a los del archivo original.

**Jersey City**: `datos/crudos/jersey_city_potholes.csv`.
- Es el conjunto «Pothole Map 2019» del Departamento de Obras Públicas, publicado en el portal oficial con licencia ODC-BY.
- Contiene 6.664 baches **reparados** entre el 18/01/2018 y el 30/10/2019.
- Cada registro trae dirección, latitud, longitud, distrito y fecha. No incluye severidad.

> La clase de los registros de Jersey City es **asignada** (M1 o M2), no observada. Los resultados sobre esa red informan sobre el desempeño de los algoritmos, no sobre el estado del pavimento de esa ciudad.

## Equipo de medición

PK-PC: Intel Core i5-14600K (14 núcleos físicos / 20 lógicos), 31,7 GB a 4800 MT/s, Windows 11 build 26200, Python 3.14.5. `entorno.py` lo registra en cada `estructura_<area>.json`. Las mediciones definitivas se toman sin otros procesos de carga significativa.

**Red vial**: `datos/derivados/cache_osm/`, respuestas de OpenStreetMap guardadas por OSMnx. © colaboradores de OpenStreetMap, disponible bajo la Open Database License (ODbL), https://www.openstreetmap.org/copyright.

## Verificación en un segundo equipo

La corrida completa se repitió en un segundo equipo (Intel Core i5-13600KF, 31,8 GB, Windows 11, Python 3.14.8), sin acceso a los resultados del equipo de medición. `src/comparar_reproduccion.py` comparó las 96.000 filas de mediciones: coincidieron en todas las magnitudes que no dependen del equipo (pares, rutas, longitudes, exposición, costos, contadores y verificación). Los tiempos dependen del equipo y no se comparan.

```bash
python src/comparar_reproduccion.py --referencia <carpeta con las tablas de referencia> --area encarnacion
```

## Licencia

El código se publica bajo la licencia MIT (archivo `LICENSE`). Los datos conservan sus propias licencias: la red vial, la ODbL de OpenStreetMap; el conjunto de Jersey City, la ODC-BY de su portal de datos abiertos; y el relevamiento de Encarnación pertenece a sus autores, que se citan en la memoria.
