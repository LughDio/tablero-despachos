# Tablero de despachos

**Estado: en construcción.** La primera versión estará lista a fines de febrero de 2027.

> Todos los datos de este proyecto son **simulados**. DistriSim es una distribuidora ficticia del AMBA: los clientes, los transportistas, las tarifas y los envíos son inventados. No uso datos de ninguna empresa donde trabajé.

## El problema

Una distribuidora que reparte en el AMBA necesita saber, todas las semanas:

- qué porcentaje de los envíos llega a tiempo y completo (OTIF),
- cuánto tarda un pedido en llegar (lead time),
- cuánto cuesta cada envío,
- en qué zonas y con qué transportistas se concentran los problemas.

## Los datos

Doce meses de pedidos (de diciembre de 2025 a noviembre de 2026): unos 50.000 envíos repartidos en 12 archivos CSV mensuales, más las tablas de incidencias, clientes, transportistas y zonas. Cada columna está explicada en el [diccionario de datos](docs/diccionario-de-datos.md).

Los datos traen a propósito errores de carga típicos, para practicar la limpieza.

## Cómo se calculan los indicadores

Están definidos en [definiciones de indicadores](docs/definiciones-kpi.md), con ejemplos y una lista de controles.

## Avance

- [x] Datos simulados y diccionario de datos
- [x] Definición de los indicadores
- [ ] Limpieza y unión de tablas con Power Query, en Excel
- [ ] Tablero en Excel
- [ ] Tablero en Power BI
- [ ] Hallazgos, capturas y resumen de una página

## Herramientas

Excel con Power Query y Power BI Desktop. Todo gratis.

---

**English summary:** Dispatch dashboard for a fictional distributor in the Buenos Aires metro area, built on simulated data. It tracks OTIF, lead time, cost per shipment and incidents by zone and carrier, first in Excel with Power Query and then in Power BI. Work in progress.
