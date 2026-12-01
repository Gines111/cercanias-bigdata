# 🚆 Cercanías Big Data

> Pipeline de Big Data que recoge en tiempo real el estado de los trenes de Cercanías, lo compara con los horarios oficiales y analiza su puntualidad.

> ⚠️ **Proyecto en desarrollo.** Este README se irá actualizando en cada fase del curso.

---

## 🗂️ Fuentes de datos

El proyecto usa datos abiertos oficiales de **Renfe Operadora** y del **Instituto Nacional de Estadística (INE)**, de todos los núcleos de Cercanías de España.

| Fuente | Organismo | Tipo de ingesta | Frecuencia | Formato | Acceso |
|---|---|---|---|---|---|
| GTFS Realtime Cercanías (retrasos, posiciones, avisos) | Renfe Operadora | Streaming | Segundos/minutos | Protobuf (`.pb`) | Público, sin clave (CC BY 4.0) |
| GTFS estático Cercanías (horarios) | Renfe Operadora | Batch | Diaria/semanal | ZIP con CSV | Público, sin clave |
| Estadística de Transporte de Viajeros | INE | Batch | Mensual | JSON / CSV | API pública, sin clave |

### 1. Renfe GTFS Realtime (streaming)

Datos en directo de los trenes de Cercanías: retrasos, posición de cada tren y avisos de incidencias.

- Avisos e incidencias: https://gtfsrt.renfe.com/alerts.pb
- Retrasos (trip updates): https://gtfsrt.renfe.com/trip_updates.pb
- Posición de los trenes (vehicle positions): https://gtfsrt.renfe.com/vehicle_positions.pb
- Ficha oficial del dataset: https://data.renfe.com/dataset/incidencias-avisos

### 2. Renfe GTFS estático (batch)

Horarios oficiales de Cercanías: estaciones, líneas, trenes y hora prevista en cada parada. Se cruza con el tiempo real mediante identificadores comunes (`trip_id`, `stop_id`).

- Descarga directa (ZIP): https://ssl.renfe.com/ftransit/Fichero_CER_FOMENTO/fomento_transit.zip
- Ficha oficial del dataset: https://data.renfe.com/dataset/horarios-cercanias

### 3. INE – Estadística de Transporte de Viajeros (batch)

Número mensual de viajeros por tipo de transporte (Cercanías, Media Distancia, Larga Distancia, Alta Velocidad…), con histórico desde 1996.

- Página de la estadística: https://www.ine.es/dyngs/INEbase/es/operacion.htm?c=Estadistica_C&cid=1254736176906&menu=resultados&idp=1254735576820
- Tabla 49359 en CSV: https://www.ine.es/jaxiT3/files/t/csv_bdsc/49359.csv
- Tabla 49359 en la API JSON: https://servicios.ine.es/wstempus/js/ES/DATOS_TABLA/49359

### Portales de referencia

- Renfe Data: https://data.renfe.com/
- Catálogo nacional de datos abiertos: https://datos.gob.es/
- Antecedente: [tren-utrera.com](https://tren-utrera.com/), app no oficial que usa estos mismos datos de Renfe.

*El análisis detallado de cada fuente (veracidad, límites, coste, etc.) está en la memoria de la práctica.*
