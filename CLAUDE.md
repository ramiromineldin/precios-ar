# precios-ar

Plataforma de datos de precios de supermercados de Argentina.
Fuente principal: dataset SEPA minorista (datos abiertos en
datos.produccion.gob.ar/dataset/sepa-precios). Fuente secundaria
(más adelante): scrapers de tiendas online.

## Sobre SEPA
- Hay un recurso por día de la semana ("Lunes", "Martes", etc.) y solo están
  disponibles los últimos 7 días: cada recurso pisa al de la semana anterior.
- La fecha real está en el título del recurso
  ("Precios SEPA Minoristas lunes, 2026-11-23"). Nunca asumir que el recurso
  "Lunes" corresponde al lunes actual: se publica con demora.
- El historial no se puede recuperar: lo que no se descarga, se pierde.

## Stack
- Python 3.12 con uv, httpx, duckdb, polars, pydantic, pytest
- Almacenamiento crudo: bucket S3-compatible (R2/B2) vía boto3
- Orquestación: GitHub Actions

## Reglas
- Los archivos crudos se guardan tal cual llegan y nunca se modifican.
- Toda descarga es idempotente: si el archivo de esa fecha ya existe en el
  bucket, no se vuelve a subir.
- Validar cada descarga (tamaño mínimo, que el zip abra) antes de guardarla.
- Si una descarga falla o viene sospechosamente chica, el job falla con error
  explícito.
- Secretos solo por variables de entorno (.env local, secrets en GitHub).
  Nunca commitear credenciales.
- Requests a sitios externos con User-Agent identificable y reintentos con
  espera exponencial.
