# Tarifas GDMTH de CFE — Datos públicos

Mirror automático del CSV de tarifas eléctricas **GDMTH** (Gran Demanda en Media Tensión Horaria) de CFE México, para consumo en Power BI, Excel, o cualquier herramienta.

## Acceso directo al CSV

**URL raw (para Power BI / scripts / curl):**
```
https://raw.githubusercontent.com/josballesterosm/cfe-tarifas-gdmth-data/main/tarifas_gdmth.csv
```

**Para descargar manualmente:** click en [`tarifas_gdmth.csv`](tarifas_gdmth.csv) → botón "Download raw file".

## Estructura del CSV

| Columna | Tipo | Ejemplo | Descripción |
|---------|------|---------|-------------|
| `division` | texto | `CENTRO SUR` | División tarifaria de CFE (17 divisiones) |
| `estado` | texto | `MORELOS` | Estado de referencia |
| `municipio` | texto | `CUERNAVACA` | Municipio de referencia |
| `anio` | entero | `2026` | Año |
| `mes` | entero | `3` | Mes (1-12) |
| `intervalo_horario` | texto | `Base` | `-`, `Base`, `Intermedia`, `Punta` |
| `cargo` | texto | `Variable (Energía)` | `Fijo`, `Variable (Energía)`, `Distribución`, `Capacidad` |
| `valor` | número | `1.539` | Valor de la tarifa |
| `Fecha` | texto | `2026-03` | YYYY-MM para filtros |

## Cobertura

- **17 divisiones** de CFE, desde **enero 2018** hasta el mes más reciente publicado.
- Actualización mensual automática (datos nuevos los primeros días de cada mes).

## Fuente

Datos públicos publicados por CRE/CNE (Comisión Nacional de Energía) y CFE. Este repo es un **mirror de solo lectura** — los datos se generan automáticamente desde un pipeline privado.

## Power BI

`Get Data → Web → URL`:
```
https://raw.githubusercontent.com/josballesterosm/cfe-tarifas-gdmth-data/main/tarifas_gdmth.csv
```
No requiere autenticación. Click "Refresh" para traer los datos más recientes.
